---
api_specs:
- filename: birinchishop-uz-account-api-openapi.yml
  format: yaml
  label: Birinchi Shop Account API
  slug: birinchishop-uz-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-account-api-openapi.yml
- filename: birinchishop-uz-ads-api-openapi.yml
  format: yaml
  label: Birinchi Shop Ads API
  slug: birinchishop-uz-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-ads-api-openapi.yml
- filename: birinchishop-uz-ai-api-openapi.yml
  format: yaml
  label: Birinchi Shop AI API
  slug: birinchishop-uz-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-ai-api-openapi.yml
- filename: birinchishop-uz-events-api-openapi.yml
  format: yaml
  label: Birinchi Shop Events API
  slug: birinchishop-uz-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-events-api-openapi.yml
- filename: birinchishop-uz-links-api-openapi.yml
  format: yaml
  label: Birinchi Shop Links API
  slug: birinchishop-uz-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-links-api-openapi.yml
- filename: birinchishop-uz-meta-api-openapi.yml
  format: yaml
  label: Birinchi Shop Meta API
  slug: birinchishop-uz-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-meta-api-openapi.yml
- filename: birinchishop-uz-offers-api-openapi.yml
  format: yaml
  label: Birinchi Shop Offers API
  slug: birinchishop-uz-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-offers-api-openapi.yml
- filename: birinchishop-uz-orders-api-openapi.yml
  format: yaml
  label: Birinchi Shop Orders API
  slug: birinchishop-uz-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-orders-api-openapi.yml
- filename: birinchishop-uz-sandbox-api-openapi.yml
  format: yaml
  label: Birinchi Shop Sandbox API
  slug: birinchishop-uz-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-sandbox-api-openapi.yml
- filename: birinchishop-uz-stats-api-openapi.yml
  format: yaml
  label: Birinchi Shop Stats API
  slug: birinchishop-uz-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-stats-api-openapi.yml
- filename: birinchishop-uz-webhooks-api-openapi.yml
  format: yaml
  label: Birinchi Shop Webhooks API
  slug: birinchishop-uz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birinchishop-uz/openapi/birinchishop-uz-webhooks-api-openapi.yml
authorization_urls:
- https://birinchishop.uz/api/v1/oauth/authorize
description: ''
docs: https://birinchishop.uz/api/v1/guide.md
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Birinchi Shop Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Birinchi Shop publishes 14 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Birinchi Shop API on a user''s behalf.


  Tokens are issued from https://birinchishop.uz/api/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Birinchi Shop
provider_slug: birinchishop-uz
schemes:
- description: 'For MCP clients (Claude.ai, ChatGPT...) only: tokens are accepted on /api/v1/mcp, not on REST endpoints. PKCE S256 required; dynamic client registration at /api/v1/oauth/register.'
  flows:
  - authorizationUrl: https://birinchishop.uz/api/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://birinchishop.uz/api/v1/oauth/token
  name: OAuth2
  source: openapi/birinchishop-uz-openapi.yml
scope_count: 14
scope_names:
- account:read
- ads:read
- ads:write
- developer:read
- developer:write
- events:read
- insights:read
- links:read
- links:write
- offers:read
- orders:read
- orders:write
- stats:read
- webhooks:manage
scopes:
- description: Read profile and balance
  flows:
  - authorizationCode
  scope: account:read
- description: Read Meta ad campaigns and their results
  flows:
  - authorizationCode
  scope: ads:read
- description: Pause ad campaigns; resume/budget changes require the partner's confirmation
  flows:
  - authorizationCode
  scope: ads:write
- description: 'Developer tools over MCP: read the API request log and usage, webhooks and deliveries, verify signatures, preview postbacks, search docs'
  flows:
  - authorizationCode
  scope: developer:read
- description: 'Developer actions over MCP: send test webhooks, redeliver events, move test orders (test keys), propose webhooks (the partner confirms)'
  flows:
  - authorizationCode
  scope: developer:write
- description: Read the event feed (order status changes)
  flows:
  - authorizationCode
  scope: events:read
- description: Read AI manager recommendations and order sale chance
  flows:
  - authorizationCode
  scope: insights:read
- description: Read tracking links
  flows:
  - authorizationCode
  scope: links:read
- description: Create tracking links
  flows:
  - authorizationCode
  scope: links:write
- description: Read the offers catalog
  flows:
  - authorizationCode
  scope: offers:read
- description: Read orders and their statuses
  flows:
  - authorizationCode
  scope: orders:read
- description: Submit orders (leads)
  flows:
  - authorizationCode
  scope: orders:write
- description: Read statistics
  flows:
  - authorizationCode
  scope: stats:read
- description: Manage webhook/postback endpoints
  flows: []
  scope: webhooks:manage
slug: birinchishop-uz-scopes
source_filename: birinchishop-uz-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://birinchishop.uz/api/v1/guide.md\nschemes:\n- name: OAuth2\n  source: openapi/birinchishop-uz-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://birinchishop.uz/api/v1/oauth/authorize\n    tokenUrl: https://birinchishop.uz/api/v1/oauth/token\n  description: 'For MCP clients (Claude.ai, ChatGPT...) only: tokens are accepted on /api/v1/mcp, not on REST endpoints. PKCE S256 required; dynamic client registration at /api/v1/oauth/register.'\nscopes:\n- scope: account:read\n  description: Read profile and balance\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: ads:read\n  description: Read Meta ad campaigns and their results\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: ads:write\n  description: Pause ad campaigns; resume/budget changes require the partner's confirmation\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: developer:read\n  description: 'Developer tools over MCP: read the API request log and usage, webhooks and deliveries, verify signatures, preview postbacks, search docs'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: developer:write\n  description: 'Developer actions over MCP: send test webhooks, redeliver events, move test orders (test keys), propose webhooks (the partner confirms)'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: events:read\n  description: Read the event feed (order status changes)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: insights:read\n  description: Read AI manager recommendations and order sale chance\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: links:read\n  description: Read tracking links\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: links:write\n  description: Create tracking links\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: offers:read\n  description: Read the offers catalog\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: orders:read\n  description: Read orders and their statuses\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: orders:write\n  description: Submit orders (leads)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: stats:read\n  description: Read statistics\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/birinchishop-uz-openapi.yml\n- scope: webhooks:manage\n  description: Manage webhook/postback endpoints\n  flows: []\n  note: API-key scope only; not offered on the OAuth (MCP) flow per the spec securitySchemes and mcp-config.json\n\
  \  sources:\n  - https://birinchishop.uz/api/v1/guide.md\ndocs: https://birinchishop.uz/api/v1/guide.md\nnotes:\n- developer:read and developer:write are MCP-only scopes, off by default.\n- ads:write cannot be granted to a test key.\n- Tools on the MCP server are filtered by the key scopes.\n"
source_yaml_url: https://artifacts.apis.io/birinchishop-uz/scopes/birinchishop-uz-scopes.yml
summary_line: 14 scopes · authorizationCode
tags:
- Affiliate Marketing
- CPA Network
- E-Commerce
- Cash on Delivery
- Uzbekistan
- Webhook
- MCP
- A2A
- Lead Generation
- Company
token_bound: false
token_urls:
- https://birinchishop.uz/api/v1/oauth/token
---
