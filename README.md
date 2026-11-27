# Keycloak 9.0.0 to Keycloak 26.7.4 Migration Guide for MOSIP Backend 1.1.5

## 1. Introduction

This document provides a step-by-step procedure to migrate Keycloak 9.0.0 to Keycloak 26.7.4 for an existing MOSIP 1.1.5 backend environment.

Keycloak 9.0.0 uses the JBoss/WildFly architecture, whereas Keycloak 26.7.4 uses the Quarkus architecture, which introduces changes in deployment, configuration, authentication, and authorization.

The objective is to migrate Keycloak without upgrading or impacting the existing MOSIP 1.1.5 backend services.

## 2. Environment Details

| Component | Version / Details |
|---|---|
| MOSIP Backend | 1.1.5 |
| Existing Keycloak | 9.0.0 (JBoss/WildFly) |
| Target Keycloak | 26.7.4 (Quarkus) |
| Deployment | Kubernetes and Helm |
| Database | PostgreSQL |
| Migration Method | Realm Export/Import and User Migration |

## 3. Prerequisites

- Access to the existing MOSIP 1.1.5 environment.
- Keycloak 9 administrator access.
- Kubernetes cluster access.
- PostgreSQL database access.
- Helm and kubectl installed.
- Python 3, jq, and curl installed.
- Access to MOSIP infrastructure and configuration repositories.
- PostgreSQL version compatible with Keycloak 26.7.4.
- Separate database for Keycloak 26.

## 4. Migration Approach

| Phase | Activity |
|---|---|
| Phase 1 | Backup existing Keycloak realms, users, and database |
| Phase 2 | Deploy Keycloak 26 as a separate instance |
| Phase 3 | Migrate realms, clients, roles, and users |
| Phase 4 | Resolve authorization and client scope compatibility issues |
| Phase 5 | Update MOSIP configurations and validate application flows |

> [!IMPORTANT]
> Keep the existing Keycloak 9 deployment operational until Keycloak 26 migration and end-to-end validation are successfully completed.

## Table of Contents

- [Part 1: Backup and Pre-Migration Preparation](#part-1-backup-and-pre-migration-preparation)
- [Part 2: Keycloak 26 Deployment](#part-2-keycloak-26-deployment)
- [Part 3: Realm Migration](#part-3-realm-migration)
- [Part 4: User Migration](#part-4-user-migration)
- [Part 5: Keycloak Authentication Validation](#part-5-keycloak-authentication-validation)
- [Part 6: Pre-Registration Realm Migration](#part-6-pre-registration-realm-migration)
- [Part 7: OpenID Client Scope Configuration](#part-7-openid-client-scope-configuration)
- [Part 8: MOSIP Configuration Updates](#part-8-mosip-configuration-updates)
- [Part 9: Final Validation](#part-9-final-validation)

---

## Part 1: Backup and Pre-Migration Preparation

### Step 1: Export Existing Keycloak Realms

Export the existing realms from Keycloak 9.

The following realms should be considered:

- `mosip`
- `pre-registration` (if available)

Follow the MOSIP Keycloak export procedure available in the following repository:

[Keycloak Export Procedure - MOSIP Infrastructure](https://github.com/mosip/mosip-infra/tree/v1.2.0.2/deployment/v3/external/iam)

The exported files should contain realm configurations and user information.

Example:

```text
keycloak-export/
├── mosip-realm.json
├── mosip-users-0.json
├── mosip-users-1.json
├── pre-registration-realm.json
└── pre-registration-users-0.json
```

### Step 2: Validate the Exported Backup

#### 2.1 Navigate to the backup directory

```bash
cd /path/to/keycloak-export
```

#### 2.2 Validate the exported JSON files

```bash
for file in mosip-*.json; do
  python3 -m json.tool "$file" >/dev/null || exit 1
  echo "VALID: $file"
done
```

Expected output:

```text
VALID: mosip-realm.json
VALID: mosip-users-0.json
VALID: mosip-users-1.json
```

This confirms that the exported files contain valid JSON syntax.

#### 2.3 Verify realm information

```bash
python3 - <<'PY'
import json

with open("mosip-realm.json") as f:
    data = json.load(f)

print("Realm:", data.get("realm"))
print("Enabled:", data.get("enabled"))
print("Clients:", len(data.get("clients", [])))
print("Realm roles:", len(data.get("roles", {}).get("realm", [])))
PY
```

Verify the following:

- Realm name is `mosip`.
- Realm is enabled.
- Expected clients are available.
- Expected realm roles are available.

#### 2.4 Verify exported users

```bash
python3 - <<'PY'
import json
from glob import glob

total = 0

for filename in sorted(glob("mosip-users-*.json")):
    with open(filename) as f:
        data = json.load(f)

    users = data.get("users", []) if isinstance(data, dict) else data

    print(filename, ":", len(users), "users")
    total += len(users)

print("Total exported users:", total)
PY
```

Record the total number of exported users for migration verification.

Repeat the same procedure for the `pre-registration` realm, if available.

### Step 3: Back Up the Existing PostgreSQL Database

#### 3.1 Check the PostgreSQL version

```bash
psql -h <DB_HOST> -p <DB_PORT> -U postgres \
  -d keycloak -c "SHOW server_version;"
```

Verify that the PostgreSQL version is supported by Keycloak 26.7.4.

If the existing PostgreSQL version is incompatible, prepare a separate PostgreSQL instance for Keycloak 26.

> [!NOTE]
> The PostgreSQL compatibility requirement applies to the Keycloak database. It does not require upgrading the existing MOSIP backend databases.

#### 3.2 Take the Keycloak database backup

```bash
pg_dump -h <DB_HOST> -p <DB_PORT> \
  -U postgres -d keycloak > keycloak9-backup.sql
```

Verify the backup file:

```bash
ls -lh keycloak9-backup.sql
```

Store the backup securely and verify that it can be restored.

#### 3.3 Create a separate database for Keycloak 26

```bash
createdb -h <DB_HOST> -p <DB_PORT> \
  -U postgres keycloak26
```

> [!WARNING]
> Use a new empty database for Keycloak 26. Do not connect Keycloak 26 directly to the existing Keycloak 9 database as part of this realm export/import procedure.

---

## Part 2: Keycloak 26 Deployment

### Step 4: Prepare the Keycloak 26 Helm Chart

Prepare a separate Helm chart to deploy Keycloak 26.7.4 without affecting the existing Keycloak 9 deployment.

The following configurations are reference configurations. Update them according to your environment and existing Helm chart structure.

#### 4.1 Update Chart.yaml

```yaml
apiVersion: v2
name: keycloak26
description: Isolated Keycloak 26 deployment for MOSIP migration
type: application
version: 0.2.0
appVersion: "26.7.4"
```

#### 4.2 Update values.template.j2

```yaml
name: keycloak26

dockerImage: quay.io/keycloak/keycloak
dockerTag: 26.7.4

keycloakExternalUrl: "https://{{ sandbox_domain_name }}/keycloak26/auth/"

ingress:
  namespace: default
  path: keycloak26

keycloak:
  httpEnabled: "true"
  httpRelativePath: "/auth"
  proxyHeaders: "xforwarded"
  hostname: "https://{{ sandbox_domain_name }}/keycloak26/auth"
  healthEnabled: "true"
```

#### 4.3 Update keycloak-dep.yaml

Configure the pod hostname:

```yaml
spec:
  hostname: kc26
```

Configure the container startup argument:

```yaml
args:
  - start
```

Configure the required environment variables:

```yaml
env:
  - name: KC_BOOTSTRAP_ADMIN_USERNAME
    value: {{ .Values.keycloakUser | quote }}

  - name: KC_BOOTSTRAP_ADMIN_PASSWORD
    value: {{ .Values.keycloakPassword | quote }}

  - name: KC_DB
    value: "postgres"

  - name: KC_DB_URL
    value: "jdbc:postgresql://{{ .Values.db.host }}:{{ .Values.db.port }}/{{ .Values.db.name }}"

  - name: KC_DB_USERNAME
    value: {{ .Values.db.user | quote }}

  - name: KC_DB_PASSWORD
    value: {{ .Values.db.password | quote }}

  - name: KC_HTTP_ENABLED
    value: "true"

  - name: KC_HTTP_PORT
    value: {{ .Values.containerPort | quote }}

  - name: KC_PROXY_HEADERS
    value: "xforwarded"

  - name: KC_FEATURES
    value: "scripts"

  - name: KC_HTTP_RELATIVE_PATH
    value: "/auth"

  - name: KC_HOSTNAME
    value: "https://{{ .Values.domain }}/keycloak26/auth"

  - name: KC_HEALTH_ENABLED
    value: "true"
```

> [!NOTE]
> Use Kubernetes Secrets for administrator and database credentials. Enabling the scripts feature does not automatically enable the import of legacy inline JavaScript authorization policies.

#### 4.4 Update ingress-file.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: {{ .Values.name }}
  namespace: {{ .Release.Namespace }}
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2

spec:
  ingressClassName: nginx
  rules:
    - host: {{ .Values.domain }}
      http:
        paths:
          - path: /{{ .Values.ingress.path }}(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: {{ .Values.name }}
                port:
                  number: {{ .Values.servicePort }}
```

#### 4.5 Update group_vars/all.yaml (Optional)

If the environment uses Ansible-based deployment, configure Keycloak 26 separately.

```yaml
# Keycloak 26 - Side-by-side deployment

Keycloak26:
  user: admin
  password: '{{ secrets.keycloak.password }}'
  url: '{{ clusters.mz.ingress.base_url }}/keycloak26'
  external_url: '{{ site.sandbox_public_url }}/keycloak26'

  db:
    name: 'keycloak26'
    host: '{{ postgres.host }}'
    port: '{{ postgres.port }}'
    user: '{{ postgres.user }}'
    password: '{{ secrets.postgres.su }}'
```

### Step 5: Deploy and Verify Keycloak 26

Deploy Keycloak 26 using the existing deployment procedure after updating the Helm chart and required configurations.

#### 5.1 Verify the Keycloak pod

```bash
kubectl get pods -n default | grep keycloak
```

Verify that both Keycloak 9 and Keycloak 26 deployments are running.

Check Keycloak 26 logs:

```bash
kubectl logs -n default deployment/keycloak26 --tail=100
```

#### 5.2 Verify the master realm

Set the Keycloak 26 URL:

```bash
export KC26_URL="https://<SANDBOX_DOMAIN>/keycloak26/auth"
```

Run:

```bash
curl -sS -o /dev/null -w "HTTP Status: %{http_code}\n" \
  "$KC26_URL/realms/master"
```

Expected output:

```text
HTTP Status: 200
```

#### 5.3 Verify the Admin Console

Open the following URL in a browser:

```text
https://<SANDBOX_DOMAIN>/keycloak26/auth/admin/
```

Log in using the Keycloak 26 administrator credentials and verify that the master realm is available.

---

## Part 3: Realm Migration

### Step 6: Import the MOSIP Realm

1. Log in to the Keycloak 26 Admin Console.
2. Open the realm dropdown.
3. Select **Create realm**.
4. Upload `mosip-realm.json`.
5. Click **Create**.

#### Keycloak 26 Compatibility Issue

During the realm import, the following error may occur due to legacy JavaScript authorization policies available in the Keycloak 9 realm export.

```text
KC-SERVICES0037:
Couldn't find policy provider with type [js]
```

Keycloak 26 does not support directly importing these legacy inline JavaScript authorization policies through the realm JSON.

The affected policies must be identified and migrated to a supported authorization approach.

### Step 7: Identify Legacy JavaScript Policies

Navigate to the exported realm directory:

```bash
cd /path/to/keycloak-export
```

#### 7.1 Identify clients using JavaScript policies

```bash
jq -r '
  .clients[] |
  select(
    any(.authorizationSettings.policies[]?; .type == "js")
  ) |
  .clientId
' mosip-realm.json
```

#### 7.2 Verify the affected policies

Example: `mosip-abis-client`

```bash
jq '
  .clients[] |
  select(.clientId == "mosip-abis-client") |
  .authorizationSettings.policies[]? |
  select(.type == "js") |
  {name, type, config}
' mosip-realm.json
```

The existing default JavaScript policy may contain:

```javascript
$evaluation.grant();
```

#### 7.3 Identify all JavaScript policy definitions

```bash
jq -r '
  .clients[] |
  .clientId as $client |
  .authorizationSettings.policies[]? |
  select(.type == "js") |
  [$client, .name, (.config.code // "" | gsub("\n"; " "))] |
  @tsv
' mosip-realm.json
```

#### 7.4 Verify policy dependencies

```bash
jq -r '
  .clients[] |
  .clientId as $client |
  .authorizationSettings.policies[]? |
  select(.type == "resource" or .type == "scope") |
  select((.config.applyPolicies // "") | contains("Default Policy")) |
  [$client, .name, .type, .config.applyPolicies] |
  @tsv
' mosip-realm.json
```

Example of the identified dependency:

| Component | Value |
|---|---|
| JavaScript Policy | Default Policy |
| Resource Permission | Default Permission |
| Referenced Policy | Default Policy |

> [!WARNING]
> Removing authorization policies and dependent permissions may change application access behavior. Perform the following modification only in an isolated migration environment. Review and replace required authorization policies before production cutover.

### Step 8: Prepare a Keycloak 26-Compatible Realm JSON

Create a modified copy of the original realm JSON without the unsupported default JavaScript policy and its dependent permissions.

#### 8.1 Generate the modified realm JSON

```bash
jq '
  .clients |= map(
    if .authorizationSettings? then
      .authorizationSettings.policies |= map(
        select(
          (.type == "js" and .name == "Default Policy") == false
          and
          (
            (
              (.type == "resource" or .type == "scope")
              and
              (.config.applyPolicies // "" | contains("Default Policy"))
            ) == false
          )
        )
      )
    else
      .
    end
  )
' mosip-realm.json > mosip-realm-kc26.json
```

The following file will be generated:

```text
mosip-realm-kc26.json
```

The original `mosip-realm.json` remains unchanged.

#### 8.2 Verify the modified realm JSON

Check for remaining JavaScript policies:

```bash
jq -r '
  [.clients[].authorizationSettings.policies[]? |
  select(.type == "js")] | length
' mosip-realm-kc26.json
```

Expected output:

```text
0
```

If other JavaScript policies remain, review them separately before importing the realm.

Validate the JSON syntax:

```bash
jq empty mosip-realm-kc26.json && echo "JSON Valid"
```

Verify both files:

```bash
ls -lh mosip-realm.json mosip-realm-kc26.json
```

### Step 9: Import the Modified MOSIP Realm

1. Log in to the Keycloak 26 Admin Console.
2. Navigate to **Manage realms → Create realm**.
3. Select **Resource file**.
4. Upload `mosip-realm-kc26.json`.
5. Verify that the realm name is `mosip`.
6. Click **Create**.

If the previous import attempt left a realm in the target environment, inspect it before retrying. Do not overwrite an existing realm without a backup.

After successful import, verify the following:

- Clients.
- Realm roles.
- Client roles.
- Authentication flows.
- Client scopes.
- Authorization configurations.

---

## Part 4: User Migration

### Step 10: Validate the Exported User Files

#### 10.1 Verify the user file structure

```bash
for file in mosip-users-[0-9]*.json; do
  echo "File: $file"

  jq '{
    type: type,
    keys: (if type == "object" then keys else [] end),
    users: (.users // [] | length)
  }' "$file"
done
```

#### 10.2 Count the exported users

```bash
jq -s '[.[].users[]?] | length' \
  mosip-users-[0-9]*.json
```

#### 10.3 Verify user information

```bash
jq '.users[0] | {
  username,
  enabled,
  realmRoles,
  clientRoles,
  credentials: [.credentials[]?.type]
}' mosip-users-0.json
```

This verifies the user role mappings and credential types without displaying password hashes.

#### 10.4 Check for duplicate usernames

```bash
jq -s '
  [.[].users[].username] |
  group_by(.) |
  map(select(length > 1) | .[0])
' mosip-users-[0-9]*.json
```

Expected output:

```json
[]
```

An empty array indicates that no duplicate usernames were identified.

### Step 11: Prepare the User Import File

Combine all numbered user export files into a single JSON file.

```bash
jq -s '{
  users: [.[].users[]]
}' mosip-users-[0-9]*.json > mosip-users-kc26.json
```

Verify the total number of users:

```bash
jq '.users | length' mosip-users-kc26.json
```

Validate the JSON file:

```bash
jq empty mosip-users-kc26.json && echo "JSON Valid"
```

Separate normal user and service account counts:

```bash
jq '{
  total_users: (.users | length),
  normal_users: (
    [.users[] | select(.serviceAccountClientId == null)] | length
  ),
  service_accounts: (
    [.users[] | select(.serviceAccountClientId != null)] | length
  )
}' mosip-users-kc26.json
```

Record these counts for post-migration verification.

### Step 12: Import Users into Keycloak 26

1. Log in to the Keycloak 26 Admin Console.
2. Select the `mosip` realm.
3. Navigate to **Realm settings → Action → Partial import**.
4. Upload `mosip-users-kc26.json`.
5. Select **Users**.
6. Choose **Skip** for existing users.
7. Click **Import**.

After importing, navigate to:

**MOSIP Realm → Users → View all users**

Verify the following:

- Expected normal users are available.
- User role mappings are available.
- Group memberships are available.
- User credentials are functional.
- Service account clients are available.
- Service account role mappings are correct.

> [!NOTE]
> Keycloak may create service account users during client creation. Verify normal users and service accounts separately instead of relying only on the total user count.

---

## Part 5: Keycloak Authentication Validation

### Step 13: Verify Client Authentication

After importing the realm and users, verify whether Keycloak 26 can successfully generate access tokens.

Example client: `mosip-auth-client`

#### 13.1 Generate an access token

```bash
export KC26_URL="https://<SANDBOX_DOMAIN>/keycloak26/auth"

read -rsp "Client secret: " CLIENT_SECRET
echo

curl -sS -X POST \
  "$KC26_URL/realms/mosip/protocol/openid-connect/token" \
  -d "grant_type=client_credentials" \
  -d "client_id=mosip-auth-client" \
  --data-urlencode "client_secret=$CLIENT_SECRET" |
  jq '{
    access_token_received: (.access_token != null),
    token_type,
    expires_in,
    error,
    error_description
  }'

unset CLIENT_SECRET
```

Expected output:

```json
{
  "access_token_received": true,
  "token_type": "Bearer",
  "expires_in": 300,
  "error": null,
  "error_description": null
}
```

If `access_token_received` is `true`, Keycloak has successfully authenticated the client and issued an access token.

The token expiration time depends on the realm configuration.

### Step 14: Verify Token Claims and Roles

Generate an access token and inspect the token payload.

```bash
read -rsp "Client secret: " CLIENT_SECRET
echo

TOKEN=$(curl -sS -X POST \
  "$KC26_URL/realms/mosip/protocol/openid-connect/token" \
  -d "grant_type=client_credentials" \
  -d "client_id=mosip-auth-client" \
  --data-urlencode "client_secret=$CLIENT_SECRET" |
  jq -r '.access_token // empty')

unset CLIENT_SECRET

if [ -n "$TOKEN" ]; then

  TOKEN_PAYLOAD=$(echo "$TOKEN" | cut -d '.' -f2 | tr '_-' '/+')

  TOKEN_PAYLOAD="${TOKEN_PAYLOAD}$(printf '%*s' \
    $(( (4 - ${#TOKEN_PAYLOAD} % 4) % 4 )) '' | tr ' ' '=')"

  printf '%s' "$TOKEN_PAYLOAD" | base64 -d 2>/dev/null |
    jq '{
      iss,
      preferred_username,
      realm_access,
      resource_access,
      scope
    }'

else
  echo "Token generation failed"
fi

unset TOKEN TOKEN_PAYLOAD
```

Verify the following claims:

| Claim | Expected Result |
|---|---|
| iss | Expected Keycloak 26 realm issuer URL |
| preferred_username | Expected client service account username |
| realm_access.roles | Required MOSIP realm roles |
| resource_access | Required client roles |
| scope | Required client scopes |

Verify that the `AUTH` role is available if required by the client.

> [!NOTE]
> Decoding the token payload is only for inspection. It does not validate the token signature, audience, or expiration.

---

## Part 6: Pre-Registration Realm Migration

### Step 15: Import the Pre-Registration Realm (If Available)

If the existing Keycloak 9 environment contains a `pre-registration` realm, migrate it using the same procedure.

1. Export the `pre-registration` realm from Keycloak 9.
2. Validate the exported JSON files.
3. Identify unsupported JavaScript authorization policies.
4. Review policy dependencies.
5. Prepare a compatible realm JSON file, if required.
6. Import the realm into Keycloak 26.
7. Import the exported users, if applicable.
8. Verify clients, roles, users, and authentication configurations.

Apply authorization policy modifications only after reviewing the affected policies and their dependencies.

---

## Part 7: OpenID Client Scope Configuration

### Step 16: Create the OpenID Client Scope

Configure the `openid` client scope where required for MOSIP 1.1.5 application compatibility.

1. Log in to the Keycloak 26 Admin Console.
2. Select the `mosip` realm.
3. Navigate to **Client scopes → Create client scope**.
4. Configure the following details:

| Field | Value |
|---|---|
| Name | openid |
| Description | Keycloak 26 compatibility |
| Type | Default |
| Protocol | OpenID Connect |
| Include in token scope | ON |

5. Click **Save**.

> [!NOTE]
> This is an environment-specific MOSIP compatibility configuration. Verify whether it is required before applying it. The standard OpenID Connect `openid` scope does not generally require a custom client scope.

### Step 17: Assign the OpenID Scope to Clients

1. Navigate to **Clients**.
2. Select the required client.

   Example: `mosip-auth-client`

3. Navigate to the **Client scopes** tab.
4. Click **Add client scope**.
5. Select `openid`.
6. Choose **Default**.
7. Save the configuration.

Repeat the procedure for all clients that require the `openid` scope.

If the `pre-registration` realm is available, configure the client scope in that realm as required.

> [!IMPORTANT]
> Client scopes are configured separately for each realm.

---

## Part 8: MOSIP Configuration Updates

### Step 18: Update Keycloak-Related Properties

After completing the realm migration and compatibility configuration, review the Keycloak-related properties in the existing MOSIP 1.1.5 configuration repository.

Identify the properties using the following command:

```bash
grep -RinE 'keycloak|openid-connect|issuer-uri|jwks' .
```

Review and update the required configurations to point to Keycloak 26.

Example:

| Configuration | Existing Keycloak 9 | Target Keycloak 26 |
|---|---|---|
| Base URL | /keycloak/auth | /keycloak26/auth |
| Realm | mosip | mosip |
| Token Endpoint | /keycloak/auth/realms/mosip/protocol/openid-connect/token | /keycloak26/auth/realms/mosip/protocol/openid-connect/token |
| Issuer URL | /keycloak/auth/realms/mosip | /keycloak26/auth/realms/mosip |

Review the following configurations wherever applicable:

- Keycloak internal URL.
- Keycloak external URL.
- Token endpoint.
- Issuer URL.
- Public key and JWKS endpoint.
- Client IDs.
- Client secrets.
- Redirect URIs.
- Realm configurations.

> [!IMPORTANT]
> Update only the required Keycloak-related configurations. The existing MOSIP backend version remains 1.1.5.

### Step 19: Restart the Required MOSIP Services

After updating the required configurations, restart the affected MOSIP services in the appropriate dependency order.

Example:

```bash
kubectl rollout restart deployment/<DEPLOYMENT_NAME> \
  -n <NAMESPACE>
```

Monitor the rollout status:

```bash
kubectl rollout status deployment/<DEPLOYMENT_NAME> \
  -n <NAMESPACE>
```

Verify the pods:

```bash
kubectl get pods -n <NAMESPACE>
```

Check the application logs:

```bash
kubectl logs -n <NAMESPACE> \
  deployment/<DEPLOYMENT_NAME> --tail=100
```

Ensure that the restarted services are running without authentication or connection errors.

---

## Part 9: Final Validation

### Step 20: Test the MOSIP Application

After completing the migration and configuration updates, perform end-to-end validation of the existing MOSIP 1.1.5 backend environment.

### Migration Validation Checklist

| Validation | Status |
|---|---|
| Keycloak 9 backup completed | Pending |
| PostgreSQL backup completed | Pending |
| Keycloak 26 deployment successful | Pending |
| Master realm accessible | Pending |
| MOSIP realm imported | Pending |
| Pre-registration realm imported, if applicable | Pending |
| All expected clients migrated | Pending |
| Realm roles migrated | Pending |
| Client roles migrated | Pending |
| Normal users migrated | Pending |
| Service accounts verified | Pending |
| User login successful | Pending |
| Client authentication successful | Pending |
| Access token generation successful | Pending |
| Token claims and roles verified | Pending |
| Authorization policies validated | Pending |
| OpenID client scopes verified | Pending |
| MOSIP configurations updated | Pending |
| MOSIP services running successfully | Pending |
| End-to-end application validation completed | Pending |

### Application-Level Validation

Validate the following MOSIP application flows wherever applicable:

- Admin Portal login.
- Pre-registration Portal login.
- Registration Client authentication.
- Authentication Manager token generation.
- ID Authentication services.
- Partner Management services.
- Service-to-service authentication.
- Role-based access control.
- Existing user authentication.
- Invalid credentials and unauthorized access rejection.

### Rollback Procedure

If any critical issue occurs during migration or application validation:

1. Stop the Keycloak 26 cutover activities.
2. Revert the Keycloak-related MOSIP configuration changes.
3. Point the MOSIP services back to the existing Keycloak 9 instance.
4. Restart the affected MOSIP services.
5. Verify authentication and application functionality.
6. Investigate the Keycloak 26 migration issue before attempting the migration again.

> [!WARNING]
> Do not delete the existing Keycloak 9 deployment or its database until the Keycloak 26 migration is fully validated and approved. Account changes made after cutover must be reconciled before rollback.

---

## Expected Outcome

After successful completion of the migration:

- Keycloak is upgraded from version 9.0.0 to 26.7.4.
- The existing MOSIP backend remains on version 1.1.5.
- Required realms, clients, roles, and users are migrated.
- Required authorization policies are compatible with Keycloak 26.
- MOSIP services successfully authenticate using Keycloak 26.
- Existing MOSIP application functionality remains operational.

## References

- [MOSIP Infrastructure Repository](https://github.com/mosip/mosip-infra)
- [MOSIP Configuration Repository](https://github.com/mosip/mosip-config)
- [MOSIP Keycloak Export Procedure](https://github.com/mosip/mosip-infra/tree/v1.2.0.2/deployment/v3/external/iam)
- [Keycloak Official Documentation](https://www.keycloak.org/documentation)
- [Keycloak Upgrading Guide](https://www.keycloak.org/docs/latest/upgrading/index.html)
- [Keycloak Server Configuration](https://www.keycloak.org/server/configuration)
- [Keycloak Import and Export](https://www.keycloak.org/server/importExport)

---

> **Disclaimer:** This migration procedure is intended for MOSIP backend version 1.1.5. Validate all configurations, authorization policies, database compatibility, and application functionality in a non-production environment before proceeding with production migration.
