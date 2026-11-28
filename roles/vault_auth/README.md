# blueprints.jenkins_integrations.vault_auth

Wire Jenkins to an existing Vault.

## Deployment model

`vault_auth` (integration).

## Inputs

All configuration is supplied via caller variables — see `meta/argument_specs.yml`. Required inputs
have no default and fail fast when missing. Jenkins TLS verification defaults to on. Set
`jenkins_integration_jenkins_ca_path` to a PEM CA bundle on the role execution host when
using a private CA. `jenkins_integration_jenkins_validate_certs: false` disables certificate
verification and should only be used deliberately in a controlled test environment.

## Non-goals

- Does not retrieve secrets — the caller resolves them and passes them in
  (see [secret consumption standard](../../../../docs/standards/BLUEPRINTS_SECRET_CONSUMPTION.md)).
- Does not deploy or configure any other product. Cross-product wiring lives in
  `blueprints.jenkins_integrations` where applicable.
