---
api_specs:
- filename: cisco-control-hub-devices-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Devices API
  slug: cisco-control-hub-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-devices-api-openapi.yml
- filename: cisco-control-hub-licenses-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Licenses API
  slug: cisco-control-hub-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-licenses-api-openapi.yml
- filename: cisco-control-hub-locations-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Locations API
  slug: cisco-control-hub-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-locations-api-openapi.yml
- filename: cisco-control-hub-organizations-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Organizations API
  slug: cisco-control-hub-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-organizations-api-openapi.yml
- filename: cisco-control-hub-people-api-openapi.yml
  format: yaml
  label: Cisco Control Hub People API
  slug: cisco-control-hub-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-people-api-openapi.yml
- filename: cisco-control-hub-workspaces-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Workspaces API
  slug: cisco-control-hub-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-workspaces-api-openapi.yml
- filename: cisco-control-hub-admin-audit-events-api-openapi.yml
  format: yaml
  label: Cisco Control Hub Admin Audit Events API
  slug: cisco-control-hub-admin-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-admin-audit-events-api-openapi.yml
- filename: cisco-control-hub-webex-admin-openapi.yml
  format: yaml
  label: Webex Admin API
  slug: cisco-control-hub-webex-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-control-hub/openapi/cisco-control-hub-webex-admin-openapi.yml
authorization_urls:
- /
- https://webexapis.com/v1/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Cisco Control Hub Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Cisco Control Hub publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Cisco Control Hub API on a user''s behalf.


  Tokens are issued from /.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Cisco Control Hub
provider_slug: cisco-control-hub
schemes:
- flows:
  - authorizationUrl: /
    flow: authorizationCode
    tokenUrl: /
  name: oauth2
  source: openapi/cisco-control-hub-webex-admin-openapi.yml
- description: OAuth 2.0 Bearer token authentication
  flows:
  - authorizationUrl: https://webexapis.com/v1/authorize
    flow: authorizationCode
    tokenUrl: https://webexapis.com/v1/access_token
  name: bearerAuth
  source: openapi/cisco-control-hub-webex-admin-openapi.yml
scope_count: 1
scope_names:
- spark:applications_token
scopes:
- description: Create access tokens for Service Apps
  flows:
  - authorizationCode
  scope: spark:applications_token
slug: cisco-control-hub-scopes
source_filename: cisco-control-hub-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/cisco-control-hub-webex-admin-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/cisco-control-hub-webex-admin-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /\n    tokenUrl: /\n- name: bearerAuth\n  source: openapi/cisco-control-hub-webex-admin-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://webexapis.com/v1/authorize\n    tokenUrl: https://webexapis.com/v1/access_token\n  description: OAuth 2.0 Bearer token authentication\nscopes:\n- scope: spark:applications_token\n  description: Create access tokens for Service Apps\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/cisco-control-hub-webex-admin-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/cisco-control-hub/scopes/cisco-control-hub-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Administration
- Calling
- Collaboration
- Communications
- Device Management
- Identity and Access Management
- Licenses
- Reporting
- Webex
token_bound: false
token_urls:
- /
- https://webexapis.com/v1/access_token
---
