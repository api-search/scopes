---
api_specs:
- filename: telerivet-com-airtimetransaction-api-openapi.yml
  format: yaml
  label: Telerivet Airtime Transaction API
  slug: telerivet-com-airtimetransaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-airtimetransaction-api-openapi.yml
- filename: telerivet-com-campaign-api-openapi.yml
  format: yaml
  label: Telerivet Campaign API
  slug: telerivet-com-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-campaign-api-openapi.yml
- filename: telerivet-com-contact-api-openapi.yml
  format: yaml
  label: Telerivet Contact API
  slug: telerivet-com-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-contact-api-openapi.yml
- filename: telerivet-com-dashboard-api-openapi.yml
  format: yaml
  label: Telerivet Dashboard API
  slug: telerivet-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-dashboard-api-openapi.yml
- filename: telerivet-com-datatable-api-openapi.yml
  format: yaml
  label: Telerivet Data Table API
  slug: telerivet-com-datatable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-datatable-api-openapi.yml
- filename: telerivet-com-group-api-openapi.yml
  format: yaml
  label: Telerivet Group API
  slug: telerivet-com-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-group-api-openapi.yml
- filename: telerivet-com-label-api-openapi.yml
  format: yaml
  label: Telerivet Label API
  slug: telerivet-com-label-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-label-api-openapi.yml
- filename: telerivet-com-message-api-openapi.yml
  format: yaml
  label: Telerivet Message API
  slug: telerivet-com-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-message-api-openapi.yml
- filename: telerivet-com-messagetemplate-api-openapi.yml
  format: yaml
  label: Telerivet Message Template API
  slug: telerivet-com-messagetemplate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-messagetemplate-api-openapi.yml
- filename: telerivet-com-organization-api-openapi.yml
  format: yaml
  label: Telerivet Organization API
  slug: telerivet-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-organization-api-openapi.yml
- filename: telerivet-com-phone-api-openapi.yml
  format: yaml
  label: Telerivet Phone API
  slug: telerivet-com-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-phone-api-openapi.yml
- filename: telerivet-com-project-api-openapi.yml
  format: yaml
  label: Telerivet Project API
  slug: telerivet-com-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-project-api-openapi.yml
- filename: telerivet-com-scheduledmessage-api-openapi.yml
  format: yaml
  label: Telerivet Scheduled Message API
  slug: telerivet-com-scheduledmessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-scheduledmessage-api-openapi.yml
- filename: telerivet-com-service-api-openapi.yml
  format: yaml
  label: Telerivet Service API
  slug: telerivet-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-service-api-openapi.yml
- filename: telerivet-com-solution-api-openapi.yml
  format: yaml
  label: Telerivet Solution API
  slug: telerivet-com-solution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-solution-api-openapi.yml
- filename: telerivet-com-storedfile-api-openapi.yml
  format: yaml
  label: Telerivet Stored File API
  slug: telerivet-com-storedfile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-storedfile-api-openapi.yml
- filename: telerivet-com-task-api-openapi.yml
  format: yaml
  label: Telerivet Task API
  slug: telerivet-com-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-task-api-openapi.yml
- filename: telerivet-com-webhook-api-openapi.yml
  format: yaml
  label: Telerivet Webhook API
  slug: telerivet-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-webhook-api-openapi.yml
- filename: telerivet-com-webhooks-api-openapi.yml
  format: yaml
  label: Telerivet Webhooks API
  slug: telerivet-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telerivet-com/openapi/telerivet-com-webhooks-api-openapi.yml
authorization_urls:
- https://telerivet.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
- deviceAuthorization
kind: oauth-scopes
layout: scope
method: derived
name: Telerivet Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Telerivet publishes 18 OAuth 2.0 scopes via the authorizationCode and deviceAuthorization flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Telerivet API on a user''s behalf.


  Tokens are issued from https://api.telerivet.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Telerivet
provider_slug: telerivet-com
schemes:
- description: OAuth 2.0 authorization. Tokens can be scoped to specific permissions and optionally restricted to a single organization.
  flows:
  - authorizationUrl: https://telerivet.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.telerivet.com/oauth/token
  - flow: deviceAuthorization
    tokenUrl: https://api.telerivet.com/oauth/token
  name: oauth2
  source: openapi/telerivet-com-openapi.json
scope_count: 18
scope_names:
- account:write
- airtime:read
- billing:read
- contacts:read
- contacts:write
- data:read
- data:write
- messages:delete
- messages:read
- messages:send
- offline_access
- projects:write
- routes:read
- routes:write
- services:read
- services:write
- stats:read
- users:read
scopes:
- description: Edit organization settings
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: account:write
- description: View airtime
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: airtime:read
- description: View billing information
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: billing:read
- description: View contacts
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: contacts:read
- description: Edit contacts
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: contacts:write
- description: View data tables
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: data:read
- description: Edit data tables
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: data:write
- description: Delete messages
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: messages:delete
- description: View messages
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: messages:read
- description: Send messages
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: messages:send
- description: Maintain access when you are not using the application
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: offline_access
- description: Edit project settings
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: projects:write
- description: View routes
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: routes:read
- description: Edit routes
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: routes:write
- description: View automated services
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: services:read
- description: Edit automated services
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: services:write
- description: View statistics
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: stats:read
- description: View user permissions
  flows:
  - authorizationCode
  - deviceAuthorization
  scope: users:read
slug: telerivet-com-scopes
source_filename: telerivet-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/telerivet-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/telerivet-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://telerivet.com/oauth/authorize\n    tokenUrl: https://api.telerivet.com/oauth/token\n  - flow: deviceAuthorization\n    tokenUrl: https://api.telerivet.com/oauth/token\n  description: OAuth 2.0 authorization. Tokens can be scoped to specific permissions and optionally\n    restricted to a single organization.\nscopes:\n- scope: account:write\n  description: Edit organization settings\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: airtime:read\n  description: View airtime\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: billing:read\n  description: View billing information\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n\
  \  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: contacts:read\n  description: View contacts\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: contacts:write\n  description: Edit contacts\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: data:read\n  description: View data tables\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: data:write\n  description: Edit data tables\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: messages:delete\n  description: Delete messages\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: messages:read\n  description: View messages\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n\
  \  - openapi/telerivet-com-openapi.json\n- scope: messages:send\n  description: Send messages\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: offline_access\n  description: Maintain access when you are not using the application\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: projects:write\n  description: Edit project settings\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: routes:read\n  description: View routes\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: routes:write\n  description: Edit routes\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: services:read\n  description: View automated services\n  flows:\n  - authorizationCode\n\
  \  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: services:write\n  description: Edit automated services\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: stats:read\n  description: View statistics\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n- scope: users:read\n  description: View user permissions\n  flows:\n  - authorizationCode\n  - deviceAuthorization\n  sources:\n  - openapi/telerivet-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/telerivet-com/scopes/telerivet-com-scopes.yml
summary_line: 18 scopes · authorizationCode/deviceAuthorization
tags:
- Messaging
- Communications
- Mobile
- Platform
token_bound: false
token_urls:
- https://api.telerivet.com/oauth/token
---
