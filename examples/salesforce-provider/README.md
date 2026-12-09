# Salesforce in an OpenShell sandbox

This example gives a sandboxed agent one Salesforce org without giving it a
Salesforce credential. The gateway mints a short-lived access token with the
OAuth 2.0 client credentials flow of an External Client App. Inside the
sandbox, `SF_ACCESS_TOKEN` holds a placeholder. The proxy replaces it with the
real token only on requests from `node` or `curl` to the one My Domain host
the profile pins.

OpenShell does not load the profile on its own. Copy it, set your My Domain,
and import it before you create the provider.

## Prerequisites

- A running OpenShell gateway with the Docker runtime
- `openshell` and `sf` on the host, with `sf` logged in to the org as an admin
- A Salesforce org with My Domain (a free Developer Edition org works)

```shell
cd examples/salesforce-provider
```

## 1. Create the External Client App and its Run As user

The client credentials flow runs as one user. Create an API only user for it,
for example on the profile "Minimum Access - API Only Integrations", and give
it only the permission sets the agent needs. Then create a local External
Client App with the `Api` scope, turn on the client credentials flow, and set
that user as Run As. Setup > External Client App Manager works, or deploy the
`ExternalClientApplication`, `ExtlClntAppOauthSettings`,
`ExtlClntAppGlobalOauthSettings`, and `ExtlClntAppOauthConfigurablePolicies`
metadata types with `sf project deploy start`.

Read the consumer key and secret into the shell without echoing them:

```shell
read -rs SF_CLIENT_ID && export SF_CLIENT_ID
read -rs SF_CLIENT_SECRET && export SF_CLIENT_SECRET
```

## 2. Import the provider profile

Replace `MYDOMAIN.my.salesforce.com` with your host. Developer Edition hosts
look like `NAME-dev-ed.develop.my.salesforce.com`.

```shell
export SF_HOST=NAME-dev-ed.develop.my.salesforce.com
sed "s/MYDOMAIN\.my\.salesforce\.com/$SF_HOST/g" salesforce.yaml > my-salesforce.yaml
openshell provider profile lint -f my-salesforce.yaml
openshell provider profile import -f my-salesforce.yaml
```

## 3. Create the provider and configure refresh

```shell
SF_ACCESS_TOKEN=pending openshell provider create --name my-org \
  --type salesforce --credential SF_ACCESS_TOKEN
openshell provider refresh configure my-org \
  --credential-key SF_ACCESS_TOKEN --strategy oauth2-client-credentials \
  --material client_id="$SF_CLIENT_ID" --secret-material-env client_secret=SF_CLIENT_SECRET
openshell provider refresh rotate my-org --credential-key SF_ACCESS_TOKEN
openshell provider refresh status my-org
```

The status shows `refreshed`. `SF_ACCESS_TOKEN=pending` is a throwaway value
that the first refresh replaces.

## 4. Run the smoke test

```shell
docker build -t localhost/sf-sandbox:latest .
openshell sandbox create --name sf --from localhost/sf-sandbox:latest \
  --provider my-org --detach -- sleep infinity
openshell sandbox exec -n sf --no-tty -- \
  env SF_INSTANCE_URL="https://$SF_HOST" bash -s < sf-login.sh
openshell sandbox exec -n sf -- sf data query -q "SELECT Name FROM Account LIMIT 3"
```

`sf` reports the Run As user and the query returns rows that user can read.

## Notes

### Why sf needs a JWT-shaped alias

`sf org login access-token` rejects any value that is not shaped like
`00D...!...` or a three part JWT whose header has `"typ": "JWT"`. The
OpenShell placeholder is neither, and prefixing it with `00D...!` makes the
proxy refuse the header. `sf-login.sh` wraps the issued placeholder as
`header.e30.OPENSHELL-RESOLVE-ENV-<suffix>`, which both accept. curl and other
REST clients can send the plain placeholder.

### Binaries

`sf` is a node script, so the process that connects is `node`. Any node
program in the sandbox can use the credential at the pinned host. Keep other
node programs out of the image, or accept that scope.

### Credential scope

The token carries the Run As user's permissions and the app's scopes. The
profile allows REST under `/services/data` and `/services/oauth2/userinfo` and
denies the token and revoke endpoints. Pin one host: a wildcard such as
`*.my.salesforce.com` would let a sandboxed process send the token to an org
it controls.

### Refresh

Salesforce returns no `expires_in` for client credentials, so `max_lifetime`
sets the refresh cadence. Keep it below the org's session timeout. A running
`sf` keeps working across rotations because the placeholder stays the same.

### Not covered

Bulk API 2.0 uploads, Streaming API, Metadata API deploys over SOAP and
Hosted MCP Servers at `api.salesforce.com` are not covered. sf telemetry is
blocked, so the image sets `SF_DISABLE_TELEMETRY=true`.

## Clean up

```shell
openshell sandbox delete sf
openshell provider delete my-org
openshell provider profile delete salesforce
```

Then rotate or delete the External Client App's consumer secret in Salesforce.
