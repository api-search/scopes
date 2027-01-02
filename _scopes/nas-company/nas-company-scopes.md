---
api_specs:
- filename: nas-company-ai-discovery-api-openapi.yml
  format: yaml
  label: Nas AI discovery API
  slug: nas-company-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nas-company/openapi/nas-company-ai-discovery-api-openapi.yml
- filename: nas-company-developer-discovery-api-openapi.yml
  format: yaml
  label: Nas Developer discovery API
  slug: nas-company-developer-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nas-company/openapi/nas-company-developer-discovery-api-openapi.yml
authorization_urls:
- https://auth.nas.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Nas Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Nas publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nas API on a user''s behalf.


  Tokens are issued from https://auth.nas.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nas
provider_slug: nas-company
schemes:
- description: OAuth for the separate hosted MCP resource https://mcp.nas.com/mcp. Public discovery and supported onboarding calls are anonymous. Live tools/list declares current tool requirements; these scope names do not change existing backend role or business access checks.
  flows:
  - authorizationUrl: https://auth.nas.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://auth.nas.com/oauth/token
  name: NasMcpOAuth
  source: openapi/nas-company-openapi.json
scope_count: 6
scope_names:
- nas.communities.read
- nas.communities.write
- nas.members.read
- nas.orders.read
- nas.products.read
- nas.products.write
scopes:
- description: Read business information
  flows:
  - authorizationCode
  scope: nas.communities.read
- description: Manage business information
  flows:
  - authorizationCode
  scope: nas.communities.write
- description: Read members
  flows:
  - authorizationCode
  scope: nas.members.read
- description: Read orders
  flows:
  - authorizationCode
  scope: nas.orders.read
- description: Read products
  flows:
  - authorizationCode
  scope: nas.products.read
- description: Manage products
  flows:
  - authorizationCode
  scope: nas.products.write
slug: nas-company-scopes
source_filename: nas-company-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/nas-company-openapi.json\nschemes:\n- name: NasMcpOAuth\n  source: openapi/nas-company-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.nas.com/oauth/authorize\n    tokenUrl: https://auth.nas.com/oauth/token\n  description: OAuth for the separate hosted MCP resource https://mcp.nas.com/mcp. Public discovery\n    and supported onboarding calls are anonymous. Live tools/list declares current tool requirements;\n    these scope names do not change existing backend role or business access checks.\nscopes:\n- scope: nas.communities.read\n  description: Read business information\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nas-company-openapi.json\n- scope: nas.communities.write\n  description: Manage business information\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nas-company-openapi.json\n- scope: nas.members.read\n  description: Read members\n  flows:\n \
  \ - authorizationCode\n  sources:\n  - openapi/nas-company-openapi.json\n- scope: nas.orders.read\n  description: Read orders\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nas-company-openapi.json\n- scope: nas.products.read\n  description: Read products\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nas-company-openapi.json\n- scope: nas.products.write\n  description: Manage products\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nas-company-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/nas-company/scopes/nas-company-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Company
- Artificial Intelligence
- Marketing
- Automation
- Software-as-a-Service
token_bound: false
token_urls:
- https://auth.nas.com/oauth/token
---
