---
api_specs:
- filename: webanto-com-catalog-api-openapi.yml
  format: yaml
  label: Webanto Catalog API
  slug: webanto-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-catalog-api-openapi.yml
- filename: webanto-com-connected-products-api-openapi.yml
  format: yaml
  label: Webanto Connected products API
  slug: webanto-com-connected-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-connected-products-api-openapi.yml
- filename: webanto-com-gateway-api-openapi.yml
  format: yaml
  label: Webanto Gateway API
  slug: webanto-com-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-gateway-api-openapi.yml
- filename: webanto-com-inference-api-openapi.yml
  format: yaml
  label: Webanto Inference API
  slug: webanto-com-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-inference-api-openapi.yml
- filename: webanto-com-jobs-api-openapi.yml
  format: yaml
  label: Webanto Jobs API
  slug: webanto-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-jobs-api-openapi.yml
- filename: webanto-com-mcp-api-openapi.yml
  format: yaml
  label: Webanto MCP API
  slug: webanto-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-mcp-api-openapi.yml
- filename: webanto-com-operations-api-openapi.yml
  format: yaml
  label: Webanto Operations API
  slug: webanto-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webanto-com/openapi/webanto-com-operations-api-openapi.yml
authorization_urls:
- https://webanto.com/account/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Webanto Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Webanto publishes 7 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Webanto API on a user''s behalf.


  Tokens are issued from https://webanto.com/api/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Webanto
provider_slug: webanto-com
schemes:
- description: 'OAuth 2.1 for the MCP endpoint and every v1 route whose scope is listed below (inference, catalog and usage routes accept API keys only). PKCE S256 is required; clients register dynamically or by Client ID Metadata Document. Discovery: https://webanto.com/.well-known/oauth-authorization-server.'
  flows:
  - authorizationUrl: https://webanto.com/account/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://webanto.com/api/v1/oauth/token
  name: mcpOAuth
  source: openapi/webanto-com-openapi.json
scope_count: 7
scope_names:
- commerce:read
- jobs:read
- memory:read
- products:enrich
- products:read
- seo:read
- social:read
scopes:
- description: Read orders and customers
  flows:
  - authorizationCode
  scope: commerce:read
- description: Read job status
  flows:
  - authorizationCode
  scope: jobs:read
- description: Search organization knowledge
  flows:
  - authorizationCode
  scope: memory:read
- description: Request AI product copy proposals
  flows:
  - authorizationCode
  scope: products:enrich
- description: Read the store catalog
  flows:
  - authorizationCode
  scope: products:read
- description: Read Search Console opportunities
  flows:
  - authorizationCode
  scope: seo:read
- description: Read social posts
  flows:
  - authorizationCode
  scope: social:read
slug: webanto-com-scopes
source_filename: webanto-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/webanto-com-openapi.json\nschemes:\n- name: mcpOAuth\n  source: openapi/webanto-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://webanto.com/account/oauth/authorize\n    tokenUrl: https://webanto.com/api/v1/oauth/token\n  description: 'OAuth 2.1 for the MCP endpoint and every v1 route whose scope is listed below\n    (inference, catalog and usage routes accept API keys only). PKCE S256 is required; clients\n    register dynamically or by Client ID Metadata Document. Discovery: https://webanto.com/.well-known/oauth-authorization-server.'\nscopes:\n- scope: commerce:read\n  description: Read orders and customers\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/webanto-com-openapi.json\n- scope: jobs:read\n  description: Read job status\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/webanto-com-openapi.json\n- scope: memory:read\n  description: Search organization\
  \ knowledge\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/webanto-com-openapi.json\n- scope: products:enrich\n  description: Request AI product copy proposals\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/webanto-com-openapi.json\n- scope: products:read\n  description: Read the store catalog\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/webanto-com-openapi.json\n- scope: seo:read\n  description: Read Search Console opportunities\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/webanto-com-openapi.json\n- scope: social:read\n  description: Read social posts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/webanto-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/webanto-com/scopes/webanto-com-scopes.yml
summary_line: 7 scopes · authorizationCode
tags:
- Artificial Intelligence
- E-Commerce
- Content Generation
- Developer API
- Software-as-a-Service
token_bound: false
token_urls:
- https://webanto.com/api/v1/oauth/token
---
