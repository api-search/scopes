---
api_specs:
- filename: writesonic-business-api-api-openapi.yml
  format: yaml
  label: Writesonic Business API
  slug: writesonic-business-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-business-api-api-openapi.yml
- filename: writesonic-business-api-openapi.yml
  format: yaml
  label: Writesonic Business API
  slug: writesonic-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-business-api-openapi.yml
- filename: writesonic-content-refresh-export-api-openapi.yml
  format: yaml
  label: Writesonic Content Refresh Export API
  slug: writesonic-content-refresh-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-content-refresh-export-api-openapi.yml
- filename: writesonic-generic-api-openapi.yml
  format: yaml
  label: Writesonic Generic API
  slug: writesonic-generic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-generic-api-openapi.yml
- filename: writesonic-geo-presence-export-api-openapi.yml
  format: yaml
  label: Writesonic Geo Presence Export API
  slug: writesonic-geo-presence-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-geo-presence-export-api-openapi.yml
- filename: writesonic-reports-api-openapi.yml
  format: yaml
  label: Writesonic Reports API
  slug: writesonic-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-reports-api-openapi.yml
- filename: writesonic-seo-auditor-export-api-openapi.yml
  format: yaml
  label: Writesonic SEO Auditor Export API
  slug: writesonic-seo-auditor-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/writesonic/openapi/writesonic-seo-auditor-export-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Writesonic Scopes
name_suffix: OAuth Scopes
note: Scopes are identity scopes from the scopes_supported of each MCP authorization server metadata document; Writesonic publishes no resource-level permission scopes.
oauth_evidence: true
overview: 'Writesonic publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Writesonic API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Writesonic
provider_slug: writesonic
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in with your Writesonic account
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email address claim
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
slug: writesonic-scopes
source_filename: writesonic-scopes.yml
source_heading: OAuth Scopes
source_url: https://mcp.platform.writesonic.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.platform.writesonic.com/.well-known/oauth-authorization-server\nsources:\n- https://mcp.platform.writesonic.com/.well-known/oauth-authorization-server\n- https://mcp.writesonic.com/.well-known/oauth-authorization-server\n- https://mcp.agents.writesonic.com/.well-known/oauth-authorization-server\napplies_to: Writesonic hosted MCP servers (OAuth). The REST APIs use API keys and declare no OAuth scopes.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in with your Writesonic account\n  servers:\n  - mcp.platform\n  - mcp\n  - mcp.agents\n- name: profile\n  description: Basic profile claims\n  servers:\n  - mcp.platform\n  - mcp\n  - mcp.agents\n- name: email\n  description: Email address claim\n  servers:\n  - mcp.platform\n  - mcp\n  - mcp.agents\n- name: offline_access\n  description: Refresh tokens\n  servers:\n  - mcp.platform\n  - mcp\nnote: Scopes are identity scopes from the scopes_supported of each\
  \ MCP authorization server metadata document; Writesonic publishes no resource-level permission scopes.\n"
source_yaml_url: https://artifacts.apis.io/writesonic/scopes/writesonic-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Generative Engine Optimization
- SEO
- Content Generation
- Marketing
- MCP
- AI Agents
token_bound: false
token_urls: []
---
