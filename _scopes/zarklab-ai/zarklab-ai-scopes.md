---
api_specs:
- filename: zarklab-ai-openapi-generated.yml
  format: yaml
  label: Zark API
  slug: zarklab-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zarklab-ai/openapi/_ae-authored/zarklab-ai-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Zark Scopes
name_suffix: OAuth Scopes
note: The OpenAPI (generated from docs) declares only an apiKey scheme. The OAuth authorization-server and protected-resource metadata (both HTTP 200 on 2026-12-24) advertise a single scope. The docs (https://docs.zarklab.ai/authentication) describe OAuth sign-in but publish no scopes reference page.
oauth_evidence: true
overview: 'Zark publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Zark API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Zark
provider_slug: zarklab-ai
schemes: []
scope_count: 1
scope_names:
- zark.media
scopes:
- description: Only scope listed in scopes_supported of the OAuth authorization server and protected-resource metadata for https://mcp.zarklab.ai/v1/mcp. No description published.
  flows: []
  scope: zark.media
slug: zarklab-ai-scopes
source_filename: zarklab-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.zarklab.ai/.well-known/oauth-authorization-server\nnote: The OpenAPI (generated from docs) declares only an apiKey scheme. The OAuth authorization-server and protected-resource metadata (both HTTP 200 on 2026-12-24) advertise a single scope. The docs (https://docs.zarklab.ai/authentication) describe OAuth sign-in but publish no scopes reference page.\nscopes:\n- name: zark.media\n  description: Only scope listed in scopes_supported of the OAuth authorization server and protected-resource metadata for https://mcp.zarklab.ai/v1/mcp. No description published.\n  source: https://mcp.zarklab.ai/.well-known/oauth-protected-resource/v1/mcp\n"
source_yaml_url: https://artifacts.apis.io/zarklab-ai/scopes/zarklab-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- Artificial Intelligence
- Education
- Generative Media
- Animation
- Video
- MCP
- AI Agents
token_bound: false
token_urls: []
---
