---
api_specs:
- filename: signals-analytics-api-openapi.yml
  format: yaml
  label: Signals Analytics API
  slug: signals-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-analytics-api-openapi.yml
- filename: signals-campaigns-api-openapi.yml
  format: yaml
  label: Signals Campaigns API
  slug: signals-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-campaigns-api-openapi.yml
- filename: signals-catalog-api-openapi.yml
  format: yaml
  label: Signals Catalog API
  slug: signals-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-catalog-api-openapi.yml
- filename: signals-connections-api-openapi.yml
  format: yaml
  label: Signals Connections API
  slug: signals-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-connections-api-openapi.yml
- filename: signals-conversations-api-openapi.yml
  format: yaml
  label: Signals Conversations API
  slug: signals-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-conversations-api-openapi.yml
- filename: signals-customers-api-openapi.yml
  format: yaml
  label: Signals Customers API
  slug: signals-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-customers-api-openapi.yml
- filename: signals-orders-api-openapi.yml
  format: yaml
  label: Signals Orders API
  slug: signals-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-orders-api-openapi.yml
- filename: signals-organization-and-agent-settings-api-openapi.yml
  format: yaml
  label: Signals Organization and agent settings API
  slug: signals-organization-and-agent-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-organization-and-agent-settings-api-openapi.yml
- filename: signals-phone-lines-api-openapi.yml
  format: yaml
  label: Signals Phone lines API
  slug: signals-phone-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-phone-lines-api-openapi.yml
- filename: signals-returns-api-openapi.yml
  format: yaml
  label: Signals Returns API
  slug: signals-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-returns-api-openapi.yml
- filename: signals-settings-api-openapi.yml
  format: yaml
  label: Signals Settings API
  slug: signals-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signals/openapi/signals-settings-api-openapi.yml
authorization_urls:
- https://api.returnsignals.com/mcp/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Signals Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Signals publishes 7 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Signals API on a user''s behalf.


  Tokens are issued from https://api.returnsignals.com/mcp/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Signals
provider_slug: signals
schemes:
- description: Organization-bound merchant-admin consent. Authorization code with S256 PKCE; resource=https://api.returnsignals.com/public-api at authorization, exchange and refresh. This release permits read operations only.
  flows:
  - authorizationUrl: https://api.returnsignals.com/mcp/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.returnsignals.com/mcp/oauth/token
  name: MerchantOAuth
  source: openapi/signals-openapi.yml
scope_count: 7
scope_names:
- admin
- analytics:read
- catalog:read
- conversation_transcripts:read
- conversations:read
- customers:read
- orders:read
scopes:
- description: Read supported merchant administrative configuration
  flows:
  - authorizationCode
  scope: admin
- description: Read merchant analytics
  flows:
  - authorizationCode
  scope: analytics:read
- description: Read catalog content
  flows:
  - authorizationCode
  scope: catalog:read
- description: Read message and transcript content
  flows:
  - authorizationCode
  scope: conversation_transcripts:read
- description: Read conversation data
  flows:
  - authorizationCode
  scope: conversations:read
- description: Read customer data
  flows:
  - authorizationCode
  scope: customers:read
- description: Read orders
  flows:
  - authorizationCode
  scope: orders:read
slug: signals-scopes
source_filename: signals-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/signals-openapi.yml\nschemes:\n- name: MerchantOAuth\n  source: openapi/signals-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.returnsignals.com/mcp/oauth/authorize\n    tokenUrl: https://api.returnsignals.com/mcp/oauth/token\n  description: Organization-bound merchant-admin consent. Authorization code with S256 PKCE;\n    resource=https://api.returnsignals.com/public-api at authorization, exchange and refresh.\n    This release permits read operations only.\nscopes:\n- scope: admin\n  description: Read supported merchant administrative configuration\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/signals-openapi.yml\n- scope: analytics:read\n  description: Read merchant analytics\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/signals-openapi.yml\n- scope: catalog:read\n  description: Read catalog content\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/signals-openapi.yml\n\
  - scope: conversation_transcripts:read\n  description: Read message and transcript content\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/signals-openapi.yml\n- scope: conversations:read\n  description: Read conversation data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/signals-openapi.yml\n- scope: customers:read\n  description: Read customer data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/signals-openapi.yml\n- scope: orders:read\n  description: Read orders\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/signals-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/signals/scopes/signals-scopes.yml
summary_line: 7 scopes · authorizationCode
tags:
- Company
- E-Commerce
- Customer Experience
- Messaging
- Returns
- Conversational AI
- Analytics
- Shopify
token_bound: false
token_urls:
- https://api.returnsignals.com/mcp/oauth/token
---
