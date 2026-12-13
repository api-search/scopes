---
api_specs:
- filename: cisco-collaboration-hybrid-solutions-admin-api-openapi.yml
  format: yaml
  label: Webex Hybrid Services API
  slug: webex-hybrid-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-devices-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Devices API
  slug: cisco-collaboration-hybrid-solutions-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-devices-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-memberships-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Memberships API
  slug: cisco-collaboration-hybrid-solutions-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-memberships-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-messages-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Messages API
  slug: cisco-collaboration-hybrid-solutions-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-messages-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-rooms-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Rooms API
  slug: cisco-collaboration-hybrid-solutions-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-rooms-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-teams-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Teams API
  slug: cisco-collaboration-hybrid-solutions-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-teams-api-openapi.yml
- filename: cisco-collaboration-hybrid-solutions-webhooks-api-openapi.yml
  format: yaml
  label: Cisco Collaboration Hybrid Solutions Webhooks API
  slug: cisco-collaboration-hybrid-solutions-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/openapi/cisco-collaboration-hybrid-solutions-webhooks-api-openapi.yml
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
name: Cisco Collaboration Hybrid Solutions Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Cisco Collaboration Hybrid Solutions publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Cisco Collaboration Hybrid Solutions API on a user''s behalf.


  Tokens are issued from /.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Cisco Collaboration Hybrid Solutions
provider_slug: cisco-collaboration-hybrid-solutions
schemes:
- flows:
  - authorizationUrl: /
    flow: authorizationCode
    tokenUrl: /
  name: oauth2
  source: openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml
- description: OAuth 2.0 Bearer token authentication
  flows:
  - authorizationUrl: https://webexapis.com/v1/authorize
    flow: authorizationCode
    tokenUrl: https://webexapis.com/v1/access_token
  name: bearerAuth
  source: openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml
scope_count: 1
scope_names:
- spark:applications_token
scopes:
- description: Create access tokens for Service Apps
  flows:
  - authorizationCode
  scope: spark:applications_token
slug: cisco-collaboration-hybrid-solutions-scopes
source_filename: cisco-collaboration-hybrid-solutions-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /\n    tokenUrl: /\n- name: bearerAuth\n  source: openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://webexapis.com/v1/authorize\n    tokenUrl: https://webexapis.com/v1/access_token\n  description: OAuth 2.0 Bearer token authentication\nscopes:\n- scope: spark:applications_token\n  description: Create access tokens for Service Apps\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/cisco-collaboration-hybrid-solutions-admin-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/cisco-collaboration-hybrid-solutions/scopes/cisco-collaboration-hybrid-solutions-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Calling
- Collaboration
- Hybrid Cloud
- Meetings
- Messaging
- Unified Communications
- Webex
token_bound: false
token_urls:
- /
- https://webexapis.com/v1/access_token
---
