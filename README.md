# OIDC DCR - Dynamic Client Registration with Helm

The `oidc-dcr` chart provides automatic client registration with OIDC providers supporting the OpenID Connect Dynamic Client Registration (DCR) protocol (such as Keycloak). It is used to automate the registration of applications that need OIDC authentication without any manual intervention and elevated privileges.

## Architecture

The chart creates a Kubernetes Job that executes a shell script to perform the dynamic client registration. The script sends a JSON payload to the specified HTTP DCR registration endpoint and processes the response to extract relevant information (like client ID and secret). This information is then stored in a Kubernetes Secret for use by other applications.

## Chart execution

To ensure the DCR registration is executed before the main application deployment and to be able to orchestrate the execution order, the chart sets [Helm](https://helm.sh/docs/topics/charts_hooks/) and [Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/) orchestration hooks to `pre-install`/`pre-upgrade` for Helm and `PreSync` for Argo CD.

All the DCR-related resources (ConfigMap, Service, ServiceAccount, Role, RoleBinding) are created first. Then, the Job is executed using all the resources previously created. The Job still has a negative hook-weight ensuring any other `pre-install`/`pre-upgrade` or `PreSync` job from the main chart is executed after.

When the OIDC provider may not be ready yet, for example when it is installed at the same time, `waitForProvider.discoveryUrl` adds an init container to the Job that waits for the provider's discovery URL to answer before the registration starts (see [Configuration](./docs/configuration.md)).

The client is registered once. On the following runs, when the Secret already exists and its client is still valid in the provider, the Job exits without modifying either of them: later changes to `request` or `mapping` are not applied. To apply them, delete the Secret. The next run registers a new client, the previous one stays in the provider until it is removed there.

## Example

- [Getting started](./docs/getting-started.md)
- [Configuration](./docs/configuration.md)
- [Data mapping](./docs/data-mapping.md)
- [Headlamp integration](./docs/example-headlamp.md)
- [Argo CD integration](./docs/example-argocd.md)
- [Airgapped clusters](./docs/airgap.md)
- [Developers](./docs/developers.md)

## Roadmap

- Validate/enrich the configuration
- Respect Helm documentation best-practices
- Fix error "Resource not found in cluster" in Argo CD
- Any other Helm best practices
