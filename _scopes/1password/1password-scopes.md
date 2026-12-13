---
api_specs:
- filename: 1password-accounts-api-openapi.yml
  format: yaml
  label: 1Password Accounts API
  slug: 1password-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-accounts-api-openapi.yml
- filename: 1password-audit-events-api-openapi.yml
  format: yaml
  label: 1Password Audit Events API
  slug: 1password-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-audit-events-api-openapi.yml
- filename: 1password-introspection-api-openapi.yml
  format: yaml
  label: 1Password Introspection API
  slug: 1password-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-introspection-api-openapi.yml
- filename: 1password-item-usages-api-openapi.yml
  format: yaml
  label: 1Password Item Usages API
  slug: 1password-item-usages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-item-usages-api-openapi.yml
- filename: 1password-sign-in-attempts-api-openapi.yml
  format: yaml
  label: 1Password Sign-In Attempts API
  slug: 1password-sign-in-attempts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-sign-in-attempts-api-openapi.yml
- filename: 1password-applications-api-openapi.yml
  format: yaml
  label: 1Password Applications API
  slug: 1password-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-applications-api-openapi.yml
- filename: 1password-audit-log-api-openapi.yml
  format: yaml
  label: 1Password Audit log API
  slug: 1password-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-audit-log-api-openapi.yml
- filename: 1password-authentication-api-openapi.yml
  format: yaml
  label: 1Password Authentication API
  slug: 1password-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-authentication-api-openapi.yml
- filename: 1password-contracts-api-openapi.yml
  format: yaml
  label: 1Password Contracts API
  slug: 1password-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-contracts-api-openapi.yml
- filename: 1password-devices-api-openapi.yml
  format: yaml
  label: 1Password Devices API
  slug: 1password-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-devices-api-openapi.yml
- filename: 1password-people-api-openapi.yml
  format: yaml
  label: 1Password People API
  slug: 1password-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-people-api-openapi.yml
- filename: 1password-scim-api-openapi.yml
  format: yaml
  label: 1Password SCIM API
  slug: 1password-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-scim-api-openapi.yml
- filename: 1password-teams-api-openapi.yml
  format: yaml
  label: 1Password Teams API
  slug: 1password-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-teams-api-openapi.yml
- filename: 1password-workflows-api-openapi.yml
  format: yaml
  label: 1Password Workflows API
  slug: 1password-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-workflows-api-openapi.yml
- filename: 1password-activity-api-openapi.yml
  format: yaml
  label: 1Password Activity API
  slug: 1password-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-activity-api-openapi.yml
- filename: 1password-files-api-openapi.yml
  format: yaml
  label: 1Password Files API
  slug: 1password-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-files-api-openapi.yml
- filename: 1password-health-api-openapi.yml
  format: yaml
  label: 1Password Health API
  slug: 1password-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-health-api-openapi.yml
- filename: 1password-items-api-openapi.yml
  format: yaml
  label: 1Password Items API
  slug: 1password-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-items-api-openapi.yml
- filename: 1password-metrics-api-openapi.yml
  format: yaml
  label: 1Password Metrics API
  slug: 1password-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-metrics-api-openapi.yml
- filename: 1password-vaults-api-openapi.yml
  format: yaml
  label: 1Password Vaults API
  slug: 1password-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1password/openapi/1password-vaults-api-openapi.yml
authorization_urls:
- https://app.trelica.com/connect/authorize
description: ''
docs: ''
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: 1Password Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: '1Password publishes 17 OAuth 2.0 scopes via the clientCredentials and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the 1Password API on a user''s behalf.


  Tokens are issued from https://app.trelica.com/connect/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: 1Password
provider_slug: 1password
schemes:
- description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization Code flow, then send it as `Authorization: Bearer <token>`.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://app.trelica.com/connect/token
  - authorizationUrl: https://app.trelica.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://app.trelica.com/connect/token
  name: oauth2
  source: openapi/1password-applications-api-openapi.yml
- description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization Code flow, then send it as `Authorization: Bearer <token>`.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://app.trelica.com/connect/token
  - authorizationUrl: https://app.trelica.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://app.trelica.com/connect/token
  name: oauth2
  source: openapi/1password-audit-log-api-openapi.yml
- description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization Code flow, then send it as `Authorization: Bearer <token>`.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://app.trelica.com/connect/token
  - authorizationUrl: https://app.trelica.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://app.trelica.com/connect/token
  name: oauth2
  source: openapi/1password-authentication-api-openapi.yml
- description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization Code flow, then send it as `Authorization: Bearer <token>`.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://app.trelica.com/connect/token
  - authorizationUrl: https://app.trelica.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://app.trelica.com/connect/token
  name: oauth2
  source: openapi/1password-contracts-api-openapi.yml
- description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization Code flow, then send it as `Authorization: Bearer <token>`.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://app.trelica.com/connect/token
  - authorizationUrl: https://app.trelica.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://app.trelica.com/connect/token
  name: oauth2
  source: openapi/1password-devices-api-openapi.yml
- description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization Code flow, then send it as `Authorization: Bearer <token>`.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://app.trelica.com/connect/token
  - authorizationUrl: https://app.trelica.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://app.trelica.com/connect/token
  name: oauth2
  source: openapi/1password-people-api-openapi.yml
- description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization Code flow, then send it as `Authorization: Bearer <token>`.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://app.trelica.com/connect/token
  - authorizationUrl: https://app.trelica.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://app.trelica.com/connect/token
  name: oauth2
  source: openapi/1password-scim-api-openapi.yml
- description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization Code flow, then send it as `Authorization: Bearer <token>`.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://app.trelica.com/connect/token
  - authorizationUrl: https://app.trelica.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://app.trelica.com/connect/token
  name: oauth2
  source: openapi/1password-teams-api-openapi.yml
- description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization Code flow, then send it as `Authorization: Bearer <token>`.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://app.trelica.com/connect/token
  - authorizationUrl: https://app.trelica.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://app.trelica.com/connect/token
  name: oauth2
  source: openapi/1password-workflows-api-openapi.yml
scope_count: 17
scope_names:
- Apps.Read
- Apps.Users.Read
- Apps.Write
- Assets.Read
- Assets.Write
- AuditLog.Read
- Contracts.Read
- Contracts.Write
- People.Read
- People.Write
- Users.Read
- Users.Write
- Workflows.Read
- Workflows.Runs.Execute
- Workflows.Runs.Read
- Workflows.Runs.ReadSecrets
- offline_access
scopes:
- description: Read-only access to applications
  flows:
  - authorizationCode
  - clientCredentials
  scope: Apps.Read
- description: Read-only access to application accounts
  flows:
  - authorizationCode
  - clientCredentials
  scope: Apps.Users.Read
- description: Write access to applications
  flows:
  - authorizationCode
  - clientCredentials
  scope: Apps.Write
- description: Read-only access to devices
  flows:
  - authorizationCode
  - clientCredentials
  scope: Assets.Read
- description: Write access to devices
  flows:
  - authorizationCode
  - clientCredentials
  scope: Assets.Write
- description: Read-only access to the audit log
  flows:
  - authorizationCode
  - clientCredentials
  scope: AuditLog.Read
- description: Read-only access to contracts
  flows:
  - authorizationCode
  - clientCredentials
  scope: Contracts.Read
- description: Write access to contracts
  flows:
  - authorizationCode
  - clientCredentials
  scope: Contracts.Write
- description: Read-only access to people and teams
  flows:
  - authorizationCode
  - clientCredentials
  scope: People.Read
- description: Write access to people and teams
  flows:
  - authorizationCode
  - clientCredentials
  scope: People.Write
- description: Read-only access to users with access to SaaS Manager
  flows:
  - authorizationCode
  - clientCredentials
  scope: Users.Read
- description: Write access to users with access to SaaS Manager
  flows:
  - authorizationCode
  - clientCredentials
  scope: Users.Write
- description: Read-only access to workflow definitions
  flows:
  - authorizationCode
  - clientCredentials
  scope: Workflows.Read
- description: Execute workflow run actions
  flows:
  - authorizationCode
  - clientCredentials
  scope: Workflows.Runs.Execute
- description: Read-only access to workflow runs
  flows:
  - authorizationCode
  - clientCredentials
  scope: Workflows.Runs.Read
- description: Read workflow run secrets
  flows:
  - authorizationCode
  - clientCredentials
  scope: Workflows.Runs.ReadSecrets
- description: Issue a refresh token alongside the access token (Authorization Code flow)
  flows:
  - authorizationCode
  - clientCredentials
  scope: offline_access
slug: 1password-scopes
source_filename: 1password-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: derived\nsource: openapi/1password-applications-api-openapi.yml, openapi/1password-audit-log-api-openapi.yml,\n  openapi/1password-authentication-api-openapi.yml, openapi/1password-contracts-api-openapi.yml,\n  openapi/1password-devices-api-openapi.yml, openapi/1password-people-api-openapi.yml, openapi/1password-scim-api-openapi.yml,\n  openapi/1password-teams-api-openapi.yml, openapi/1password-workflows-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/1password-applications-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://app.trelica.com/connect/token\n  - flow: authorizationCode\n    authorizationUrl: https://app.trelica.com/connect/authorize\n    tokenUrl: https://app.trelica.com/connect/token\n  description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization\n    Code flow, then send it as `Authorization: Bearer <token>`.'\n- name: oauth2\n  source: openapi/1password-audit-log-api-openapi.yml\n\
  \  flows:\n  - flow: clientCredentials\n    tokenUrl: https://app.trelica.com/connect/token\n  - flow: authorizationCode\n    authorizationUrl: https://app.trelica.com/connect/authorize\n    tokenUrl: https://app.trelica.com/connect/token\n  description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization\n    Code flow, then send it as `Authorization: Bearer <token>`.'\n- name: oauth2\n  source: openapi/1password-authentication-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://app.trelica.com/connect/token\n  - flow: authorizationCode\n    authorizationUrl: https://app.trelica.com/connect/authorize\n    tokenUrl: https://app.trelica.com/connect/token\n  description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization\n    Code flow, then send it as `Authorization: Bearer <token>`.'\n- name: oauth2\n  source: openapi/1password-contracts-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl:\
  \ https://app.trelica.com/connect/token\n  - flow: authorizationCode\n    authorizationUrl: https://app.trelica.com/connect/authorize\n    tokenUrl: https://app.trelica.com/connect/token\n  description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization\n    Code flow, then send it as `Authorization: Bearer <token>`.'\n- name: oauth2\n  source: openapi/1password-devices-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://app.trelica.com/connect/token\n  - flow: authorizationCode\n    authorizationUrl: https://app.trelica.com/connect/authorize\n    tokenUrl: https://app.trelica.com/connect/token\n  description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization\n    Code flow, then send it as `Authorization: Bearer <token>`.'\n- name: oauth2\n  source: openapi/1password-people-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://app.trelica.com/connect/token\n  - flow: authorizationCode\n\
  \    authorizationUrl: https://app.trelica.com/connect/authorize\n    tokenUrl: https://app.trelica.com/connect/token\n  description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization\n    Code flow, then send it as `Authorization: Bearer <token>`.'\n- name: oauth2\n  source: openapi/1password-scim-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://app.trelica.com/connect/token\n  - flow: authorizationCode\n    authorizationUrl: https://app.trelica.com/connect/authorize\n    tokenUrl: https://app.trelica.com/connect/token\n  description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization\n    Code flow, then send it as `Authorization: Bearer <token>`.'\n- name: oauth2\n  source: openapi/1password-teams-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://app.trelica.com/connect/token\n  - flow: authorizationCode\n    authorizationUrl: https://app.trelica.com/connect/authorize\n\
  \    tokenUrl: https://app.trelica.com/connect/token\n  description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization\n    Code flow, then send it as `Authorization: Bearer <token>`.'\n- name: oauth2\n  source: openapi/1password-workflows-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://app.trelica.com/connect/token\n  - flow: authorizationCode\n    authorizationUrl: https://app.trelica.com/connect/authorize\n    tokenUrl: https://app.trelica.com/connect/token\n  description: 'OAuth 2.0. Obtain an access token via the Client Credentials or Authorization\n    Code flow, then send it as `Authorization: Bearer <token>`.'\nscopes:\n- scope: Apps.Read\n  description: Read-only access to applications\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n\
  \  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Apps.Users.Read\n  description: Read-only access to application accounts\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Apps.Write\n  description: Write access to applications\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n\
  \  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Assets.Read\n  description: Read-only access to devices\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Assets.Write\n  description: Write access\
  \ to devices\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: AuditLog.Read\n  description: Read-only access to the audit log\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n\
  \  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Contracts.Read\n  description: Read-only access to contracts\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Contracts.Write\n  description: Write access to contracts\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n\
  \  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: People.Read\n  description: Read-only access to people and teams\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: People.Write\n  description: Write access to people and teams\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n\
  \  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Users.Read\n  description: Read-only access to users with access to SaaS Manager\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Users.Write\n\
  \  description: Write access to users with access to SaaS Manager\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Workflows.Read\n  description: Read-only access to workflow definitions\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n\
  \  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Workflows.Runs.Execute\n  description: Execute workflow run actions\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Workflows.Runs.Read\n  description: Read-only access to workflow runs\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n\
  \  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: Workflows.Runs.ReadSecrets\n  description: Read workflow run secrets\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n- scope: offline_access\n  description: Issue a refresh token alongside the access token (Authorization Code flow)\n  flows:\n  - authorizationCode\n\
  \  - clientCredentials\n  sources:\n  - openapi/1password-applications-api-openapi.yml\n  - openapi/1password-audit-log-api-openapi.yml\n  - openapi/1password-authentication-api-openapi.yml\n  - openapi/1password-contracts-api-openapi.yml\n  - openapi/1password-devices-api-openapi.yml\n  - openapi/1password-people-api-openapi.yml\n  - openapi/1password-scim-api-openapi.yml\n  - openapi/1password-teams-api-openapi.yml\n  - openapi/1password-workflows-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/1password/scopes/1password-scopes.yml
summary_line: 17 scopes · clientCredentials/authorizationCode
tags:
- Password Manager
- Passwords
- Security
- Secrets
- Canada
token_bound: false
token_urls:
- https://app.trelica.com/connect/token
---
