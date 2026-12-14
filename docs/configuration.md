# Configuration

The Helm chart is configured with the following properties.

- `enabled`  
  Placeholder property to use when defining this chart as a dependency in an umbrella chart.

- `image`  
  The image used to run the registration script. It embeds `curl`, `jq` and `kubectl`, nothing is downloaded when the job starts. See [Airgapped clusters](./airgap.md).
  - `registry`  
    Registry hosting the image. Leave empty to use the repository name only. (Default: `quay.io`)
  - `repository`  
    Repository of the image. A custom image must provide `sh`, `curl`, `jq` and `kubectl`. (Default: `adaltas/oidc-dcr-job`)
  - `tag`  
    Tag of the image. (Default: the chart version)
  - `pullPolicy`  
    Kubernetes image pull policy, `Always`, `IfNotPresent` or `Never`. (Default: `IfNotPresent`)
  - `pullSecrets`  
    List of secret names used to pull the image from a private registry. (Default: `[]`)

- `mapping`
  - `useDefault`  
    Controls the key generation for the output object. If set to `true`, all alias keys defined in the `defaultKeys` section will be injected into the secret (default option). If `false`, only custom keys defined manually will be included. It is possible to set custom keys while keeping the default ones by setting `useDefault` to `true`. In this case, the custom keys will overwrite the default ones if they share the same name.
  - `keyMapping`  
    Defines custom mappings between the DCR response fields and the keys in the Kubernetes Secret. The keys represent the desired field names in the output secret, while the values specify how to extract or define the corresponding values from the DCR response. Values starting with a dot (`.`) are **Dynamic Fields**. They name a top-level field of the DCR JSON response (e.g., `.client_id` is replaced by the registered client ID). Nested paths and other `jq` filters are not supported. Values without a leading dot are **Static Fields** and are written directly as hard-coded strings.
  - `defaultKeys`  
    A pre-defined set of common mappings in different naming conventions to provide a "ready to use" configuration for the most common use cases.

- `registrationUrl`  
  The OIDC provider registration URL used to process the dynamic registration.

- `registrationToken`  
  Bearer token for authenticated registration, such as a Keycloak initial access token. Leave it empty for an anonymous registration.
  - `secretName`  
    Name of an existing Secret of the release namespace holding the token. When set, the Job mounts the Secret and sends the token in the `Authorization: Bearer` header of the registration request. (Default: `""`)
  - `secretKey`  
    Key of the token in the Secret. (Default: `token`)

- `ttlSeconds`  
  Time-to-live duration (in seconds) to preserve the Kubernetes Job, and the logs of its pod, after it finishes, for debugging purposes. `0` deletes the Job as soon as it finishes. (Default: `0`)

- `backoffLimit`  
  Number of retries of the Job before it is marked as failed. Raise it when the OIDC provider may refuse the first registrations, for example while its configuration is being applied. (Default: `1`)

- `waitForProvider`  
  Waits for the OIDC provider before registering the client.
  - `discoveryUrl`  
    OIDC discovery URL of the provider, for example `https://keycloak.example.com/realms/my-realm/.well-known/openid-configuration`. When set, the Job gets a `wait-oidc-provider` init container (same image, pull policy, `curl` options and volume mounts, the CA certificate included, as the registration container) that polls the URL every 5 seconds, for up to `ttlSeconds`, until it answers with JSON. Use it when the chart is installed along with the provider: the registration script does not check the HTTP status of its request and would fail on the error page of a provider that is still starting. (Default: `""`, no init container)
  - `ttlSeconds`  
    Maximum duration of the wait, in seconds. When the provider has not answered by then, the init container fails, and the Job retries according to `backoffLimit`. (Default: `600`)

- `waitForDns`  
  Waits for the reverse DNS record of the Job pod before registering the client.
  - `ttlSeconds`  
    Maximum duration of the wait, in seconds. Providers such as Keycloak with its "Trusted Hosts" client registration policy reverse-resolve the IP of the caller. The headless Service publishes the pod as soon as it has an IP, but the record takes a few seconds to appear. The registration script polls the reverse DNS of the pod IP every second until it resolves, then registers the client. When no record shows up in time, the script fails with exit code `2`, and the Job retries according to `backoffLimit`. `0` disables the wait. (Default: `60`)

- `request`  
  The JSON payload sent to the OIDC identity provider during registration is defined under the `request` section. It is only used by the first registration, see [Chart execution](../README.md#chart-execution). It supports all the standard fields defined in the OpenID Connect Dynamic Client Registration specification, as well as some Keycloak-specific extensions. The most common fields are:
  - `application_type`  
    Kind of the application. Supported values are `native` or `web`. (Default: `"web"`)
  - `client_name`  
    The display name of the OIDC client shown on login and consent screens. (Default: `""`)
  - `logo_uri`  
    URL pointing to the logo of the client application. (Default: `""`)
  - `grant_types`  
    OAuth 2.0 grant types that the client restricts itself to using. (Default: `["authorization_code"]`, used by the provider when omitted)
  - `redirect_uris`  
    List of allowed callback URLs where the identity provider can redirect users after authentication. Required when `grant_types` contains `authorization_code` or `implicit`, or is omitted (the provider then uses `authorization_code`). A client which does not sign users in, for example with the `client_credentials` grant only, does not need it.
  - `response_types`  
    List of expected OAuth 2.0 response type values (e.g., `code`). (Default: `[]`)
  - `client_uri`  
    URL of the home page of the client application. (Default: `""`)
  - `token_endpoint_auth_method`  
    Authentication method used by the client at the token endpoint. Supported values include `client_secret_basic`, `client_secret_post`, `client_secret_jwt`, `private_key_jwt`, and `none`. Using none creates a public client (client without secret) (Default: `client_secret_basic`)
  - `scope`  
    Space-separated list of OAuth 2.0 scopes that the client restricts itself to using. (when not specified, the provider may assign all the default client scopes)

- `tls`  
  Use of TLS in client creation via the DCR API. `insecure` and `certificate` are mutually exclusive, and both require an `https` registration URL.
  - `insecure`  
    Use the `insecure` option of the `curl` command. Supported values are `true` or `false`. (Default: `false`)
  - `certificate`  
    Name of an existing Secret of the release namespace holding the CA certificate of the provider in its `ca.crt` key. It is mounted into the Job and passed to `curl` with the `--cacert` option. (Default: `""`)

- `secret`  
  Control the name for the created Kubernetes Secret. If left empty, the Helm release name is used.

- `fullnameOverride`  
  Name of the Job, its ConfigMap and its RoleBinding, and prefix of the headless Service (`<name>-headless`, selecting the Job's pod). Every registration of a namespace needs its own name, for example two releases of the chart, or two clients registered by the same umbrella chart. (Default: `dcr`)

- `commonLabels`  
  Labels added to every object of the chart and to the pod of the Job, for example `app.kubernetes.io/instance` to group the objects with the application registering the client. (Default: `{}`)

- `security`  
  Names of the Kubernetes ServiceAccount and RBAC role used to execute the Job and grant it permissions to create the Secret.
  - `security.serviceAccount`  
    Name of the Kubernetes ServiceAccount used to execute the job. (Default: `fullnameOverride`, then `<Chart name>`)
  - `security.role`  
    Name of the RBAC role associated with the ServiceAccount to grant Secret creation permissions. (Default: `fullnameOverride`, then `<Chart name>`)

## Keycloak Notes

Some DCR fields are not supported by Keycloak (e.g., `contacts`). Those fields can still be included in the `request` section but will be ignored by Keycloak and won't be present in the response.
