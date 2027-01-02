---
api_specs:
- filename: portoperatingsystem-com-access-control-api-openapi.yml
  format: yaml
  label: Port OS Access control API
  slug: portoperatingsystem-com-access-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-access-control-api-openapi.yml
- filename: portoperatingsystem-com-auth-links-api-openapi.yml
  format: yaml
  label: Port OS Auth Links API
  slug: portoperatingsystem-com-auth-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-auth-links-api-openapi.yml
- filename: portoperatingsystem-com-clients-api-openapi.yml
  format: yaml
  label: Port OS Clients API
  slug: portoperatingsystem-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-clients-api-openapi.yml
- filename: portoperatingsystem-com-endpoint-group-routes-api-openapi.yml
  format: yaml
  label: Port OS Endpoint Group Routes API
  slug: portoperatingsystem-com-endpoint-group-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoint-group-routes-api-openapi.yml
- filename: portoperatingsystem-com-endpoint-groups-api-openapi.yml
  format: yaml
  label: Port OS Endpoint Groups API
  slug: portoperatingsystem-com-endpoint-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoint-groups-api-openapi.yml
- filename: portoperatingsystem-com-endpoint-simulators-api-openapi.yml
  format: yaml
  label: Port OS Endpoint Simulators API
  slug: portoperatingsystem-com-endpoint-simulators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoint-simulators-api-openapi.yml
- filename: portoperatingsystem-com-endpoints-api-openapi.yml
  format: yaml
  label: Port OS Endpoints API
  slug: portoperatingsystem-com-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-endpoints-api-openapi.yml
- filename: portoperatingsystem-com-media-api-openapi.yml
  format: yaml
  label: Port OS Media API
  slug: portoperatingsystem-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-media-api-openapi.yml
- filename: portoperatingsystem-com-messages-api-openapi.yml
  format: yaml
  label: Port OS Messages API
  slug: portoperatingsystem-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-messages-api-openapi.yml
- filename: portoperatingsystem-com-oauth-flows-api-openapi.yml
  format: yaml
  label: Port OS OAuth flows API
  slug: portoperatingsystem-com-oauth-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-oauth-flows-api-openapi.yml
- filename: portoperatingsystem-com-plugins-api-openapi.yml
  format: yaml
  label: Port OS Plugins API
  slug: portoperatingsystem-com-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-plugins-api-openapi.yml
- filename: portoperatingsystem-com-principals-api-openapi.yml
  format: yaml
  label: Port OS Principals API
  slug: portoperatingsystem-com-principals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-principals-api-openapi.yml
- filename: portoperatingsystem-com-relationships-api-openapi.yml
  format: yaml
  label: Port OS Relationships API
  slug: portoperatingsystem-com-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-relationships-api-openapi.yml
- filename: portoperatingsystem-com-routes-api-openapi.yml
  format: yaml
  label: Port OS Routes API
  slug: portoperatingsystem-com-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-routes-api-openapi.yml
- filename: portoperatingsystem-com-secrets-api-openapi.yml
  format: yaml
  label: Port OS Secrets API
  slug: portoperatingsystem-com-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-secrets-api-openapi.yml
- filename: portoperatingsystem-com-subscriptions-api-openapi.yml
  format: yaml
  label: Port OS Subscriptions API
  slug: portoperatingsystem-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-subscriptions-api-openapi.yml
- filename: portoperatingsystem-com-tokens-api-openapi.yml
  format: yaml
  label: Port OS Tokens API
  slug: portoperatingsystem-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/portoperatingsystem-com/openapi/portoperatingsystem-com-tokens-api-openapi.yml
authorization_urls:
- https://auth.portoperatingsystem.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Port OS Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Port OS publishes 14 OAuth 2.0 scopes via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Port OS API on a user''s behalf.


  Tokens are issued from https://auth.portoperatingsystem.com/auth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Port OS
provider_slug: portoperatingsystem-com
schemes:
- description: OAuth2 authentication using the OAuth2 flow.
  flows:
  - authorizationUrl: https://auth.portoperatingsystem.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://auth.portoperatingsystem.com/auth/token
  - flow: clientCredentials
    tokenUrl: https://auth.portoperatingsystem.com/auth/token
  name: oauth2
  source: openapi/portoperatingsystem-com-openapi.yaml
scope_count: 14
scope_names:
- access-control-rule:read
- access-control-rule:write
- endpoint:read
- endpoint:write
- group:manage
- group:read
- message:read
- message:send
- principal:read
- principal:write
- secret:read
- secret:write
- subscription:read
- subscription:write
scopes:
- description: Read resource rules.
  flows:
  - authorizationCode
  scope: access-control-rule:read
- description: Manage resource rules.
  flows:
  - authorizationCode
  scope: access-control-rule:write
- description: View authorized devices, connected services and their state.
  flows:
  - authorizationCode
  scope: endpoint:read
- description: Manage authorized devices, connected services and provider connections.
  flows:
  - authorizationCode
  scope: endpoint:write
- description: Manage authorized groups and membership.
  flows:
  - authorizationCode
  scope: group:manage
- description: View authorized rooms, device groups and their members.
  flows:
  - authorizationCode
  scope: group:read
- description: Read authorized messages.
  flows:
  - authorizationCode
  scope: message:read
- description: Dispatch capability messages to authorized targets.
  flows:
  - authorizationCode
  scope: message:send
- description: Read principals.
  flows:
  - authorizationCode
  scope: principal:read
- description: Manage principals.
  flows:
  - authorizationCode
  scope: principal:write
- description: Read secrets.
  flows:
  - authorizationCode
  scope: secret:read
- description: Manage secrets.
  flows:
  - authorizationCode
  scope: secret:write
- description: Read authorized subscriptions.
  flows:
  - authorizationCode
  scope: subscription:read
- description: Manage authorized subscriptions.
  flows:
  - authorizationCode
  scope: subscription:write
slug: portoperatingsystem-com-scopes
source_filename: portoperatingsystem-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/portoperatingsystem-com-openapi.yaml\nschemes:\n- name: oauth2\n  source: openapi/portoperatingsystem-com-openapi.yaml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.portoperatingsystem.com/oauth/authorize\n    tokenUrl: https://auth.portoperatingsystem.com/auth/token\n  - flow: clientCredentials\n    tokenUrl: https://auth.portoperatingsystem.com/auth/token\n  description: OAuth2 authentication using the OAuth2 flow.\nscopes:\n- scope: access-control-rule:read\n  description: Read resource rules.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: access-control-rule:write\n  description: Manage resource rules.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: endpoint:read\n  description: View authorized devices, connected services and their state.\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: endpoint:write\n  description: Manage authorized devices, connected services and provider connections.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: group:manage\n  description: Manage authorized groups and membership.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: group:read\n  description: View authorized rooms, device groups and their members.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: message:read\n  description: Read authorized messages.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: message:send\n  description: Dispatch capability messages to authorized targets.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: principal:read\n\
  \  description: Read principals.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: principal:write\n  description: Manage principals.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: secret:read\n  description: Read secrets.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: secret:write\n  description: Manage secrets.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: subscription:read\n  description: Read authorized subscriptions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n- scope: subscription:write\n  description: Manage authorized subscriptions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/portoperatingsystem-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/portoperatingsystem-com/scopes/portoperatingsystem-com-scopes.yml
summary_line: 14 scopes · authorizationCode/clientCredentials
tags:
- Smart Home
- Open Source
- AI Integration
- Home Automation
- MCP
token_bound: false
token_urls:
- https://auth.portoperatingsystem.com/auth/token
---
