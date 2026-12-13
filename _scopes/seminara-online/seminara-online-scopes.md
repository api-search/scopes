---
api_specs:
- filename: seminara-online-agent-api-openapi.yml
  format: yaml
  label: Seminara Agent API
  slug: seminara-online-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-agent-api-openapi.yml
- filename: seminara-online-ask-api-openapi.yml
  format: yaml
  label: Seminara Ask API
  slug: seminara-online-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-ask-api-openapi.yml
- filename: seminara-online-auth-api-openapi.yml
  format: yaml
  label: Seminara Auth API
  slug: seminara-online-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-auth-api-openapi.yml
- filename: seminara-online-jobs-api-openapi.yml
  format: yaml
  label: Seminara Jobs API
  slug: seminara-online-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-jobs-api-openapi.yml
- filename: seminara-online-pap-api-openapi.yml
  format: yaml
  label: Seminara Pap API
  slug: seminara-online-pap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-pap-api-openapi.yml
- filename: seminara-online-pricing-api-openapi.yml
  format: yaml
  label: Seminara Pricing API
  slug: seminara-online-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-pricing-api-openapi.yml
- filename: seminara-online-sandbox-api-openapi.yml
  format: yaml
  label: Seminara Sandbox API
  slug: seminara-online-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-sandbox-api-openapi.yml
- filename: seminara-online-webhooks-api-openapi.yml
  format: yaml
  label: Seminara Webhooks API
  slug: seminara-online-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-webhooks-api-openapi.yml
authorization_urls:
- https://seminara.online/activate
description: ''
docs: ''
flows:
- authorizationCode
- clientCredentials
- device
kind: oauth-scopes
layout: scope
method: derived
name: Seminara Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Seminara publishes 8 OAuth 2.0 scopes via the authorizationCode, clientCredentials, and device flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Seminara API on a user''s behalf.


  Tokens are issued from https://seminara.online/api/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Seminara
provider_slug: seminara-online
schemes:
- description: OAuth 2.0 Authorization for autonomous agents and CLI clients.
  flows:
  - authorizationUrl: https://seminara.online/activate
    flow: authorizationCode
    tokenUrl: https://seminara.online/api/v1/oauth/token
  - flow: clientCredentials
    tokenUrl: https://seminara.online/api/v1/oauth/token
  - flow: device
    tokenUrl: https://seminara.online/api/v1/oauth/device/token
  name: OAuth2
  source: openapi/seminara-online-openapi.json
scope_count: 8
scope_names:
- analytics:read
- attendee:act
- checkout:write
- leads:read
- leads:write
- poppy:browser-sign-in
- sessions:read
- sessions:write
scopes:
- description: Read attendee engagement metrics and analytics
  flows:
  - authorizationCode
  - clientCredentials
  - device
  scope: analytics:read
- description: Participate as an attendee and field live voice Q&A during briefings
  flows:
  - authorizationCode
  - clientCredentials
  - device
  scope: attendee:act
- description: Initiate autonomous subscription upgrades and credit purchases
  flows:
  - authorizationCode
  - clientCredentials
  - device
  scope: checkout:write
- description: Export attendee contact details and intent signals
  flows:
  - authorizationCode
  - clientCredentials
  - device
  scope: leads:read
- description: Submit attendee contact details and lead conversion interest
  flows:
  - authorizationCode
  - clientCredentials
  - device
  scope: leads:write
- description: Delegate browser sign-in session to personal agent
  flows:
  - authorizationCode
  - clientCredentials
  - device
  scope: poppy:browser-sign-in
- description: Read briefing sessions, slide outlines, and attendee metrics
  flows:
  - authorizationCode
  - clientCredentials
  - device
  scope: sessions:read
- description: Create and modify interactive live briefing sessions
  flows:
  - authorizationCode
  - clientCredentials
  - device
  scope: sessions:write
slug: seminara-online-scopes
source_filename: seminara-online-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/seminara-online-openapi.json\nschemes:\n- name: OAuth2\n  source: openapi/seminara-online-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://seminara.online/activate\n    tokenUrl: https://seminara.online/api/v1/oauth/token\n  - flow: clientCredentials\n    tokenUrl: https://seminara.online/api/v1/oauth/token\n  - flow: device\n    tokenUrl: https://seminara.online/api/v1/oauth/device/token\n  description: OAuth 2.0 Authorization for autonomous agents and CLI clients.\nscopes:\n- scope: analytics:read\n  description: Read attendee engagement metrics and analytics\n  flows:\n  - authorizationCode\n  - clientCredentials\n  - device\n  sources:\n  - openapi/seminara-online-openapi.json\n- scope: attendee:act\n  description: Participate as an attendee and field live voice Q&A during briefings\n  flows:\n  - authorizationCode\n  - clientCredentials\n  - device\n  sources:\n  - openapi/seminara-online-openapi.json\n\
  - scope: checkout:write\n  description: Initiate autonomous subscription upgrades and credit purchases\n  flows:\n  - authorizationCode\n  - clientCredentials\n  - device\n  sources:\n  - openapi/seminara-online-openapi.json\n- scope: leads:read\n  description: Export attendee contact details and intent signals\n  flows:\n  - authorizationCode\n  - clientCredentials\n  - device\n  sources:\n  - openapi/seminara-online-openapi.json\n- scope: leads:write\n  description: Submit attendee contact details and lead conversion interest\n  flows:\n  - authorizationCode\n  - clientCredentials\n  - device\n  sources:\n  - openapi/seminara-online-openapi.json\n- scope: poppy:browser-sign-in\n  description: Delegate browser sign-in session to personal agent\n  flows:\n  - authorizationCode\n  - clientCredentials\n  - device\n  sources:\n  - openapi/seminara-online-openapi.json\n- scope: sessions:read\n  description: Read briefing sessions, slide outlines, and attendee metrics\n  flows:\n  - authorizationCode\n\
  \  - clientCredentials\n  - device\n  sources:\n  - openapi/seminara-online-openapi.json\n- scope: sessions:write\n  description: Create and modify interactive live briefing sessions\n  flows:\n  - authorizationCode\n  - clientCredentials\n  - device\n  sources:\n  - openapi/seminara-online-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/seminara-online/scopes/seminara-online-scopes.yml
summary_line: 8 scopes · authorizationCode/clientCredentials/device
tags:
- Company
- Artificial Intelligence
- Live Briefing
- B2B
- Software-as-a-Service
token_bound: false
token_urls:
- https://seminara.online/api/v1/oauth/token
- https://seminara.online/api/v1/oauth/device/token
---
