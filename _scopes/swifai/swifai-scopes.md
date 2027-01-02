---
api_specs:
- filename: swifai-openapi-generated.yml
  format: yaml
  label: Swif.ai Public API
  slug: swif-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swifai/openapi/_ae-authored/swifai-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://help.swif.ai/en/articles/17683909-swif-mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Swif.ai Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Swif.ai publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Swif.ai API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Swif.ai
provider_slug: swifai
schemes: []
scope_count: 2
scope_names:
- swif:read
- offline_access
scopes:
- description: Advertised in scopes_supported and the WWW-Authenticate challenge of the Swif MCP server.
  flows: []
  scope: swif:read
- description: Refresh-token access; advertised in scopes_supported (grant types authorization_code and refresh_token).
  flows: []
  scope: offline_access
slug: swifai-scopes
source_filename: swifai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.swifteam.com/.well-known/oauth-authorization-server\nname: Swif.ai OAuth scopes\napplies_to: Swif MCP server (mcp.swifteam.com); the REST API uses API keys, not OAuth.\ndocs: https://help.swif.ai/en/articles/17683909-swif-mcp-server\nscopes:\n- name: swif:read\n  description: Advertised in scopes_supported and the WWW-Authenticate challenge of the Swif MCP server.\n- name: offline_access\n  description: Refresh-token access; advertised in scopes_supported (grant types authorization_code and refresh_token).\n"
source_yaml_url: https://artifacts.apis.io/swifai/scopes/swifai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Device Management
- Mobile Device Management
- Unified Endpoint Management
- Compliance
- Security
- MCP
- Identity and Access Management
token_bound: false
token_urls: []
---
