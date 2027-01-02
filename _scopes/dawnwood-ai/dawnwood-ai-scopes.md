---
api_specs:
- filename: dawnwood-ai-contents-api-openapi.yml
  format: yaml
  label: Dawnwood Contents API
  slug: dawnwood-ai-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dawnwood-ai/openapi/dawnwood-ai-contents-api-openapi.yml
- filename: dawnwood-ai-models-api-openapi.yml
  format: yaml
  label: Dawnwood Models API
  slug: dawnwood-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dawnwood-ai/openapi/dawnwood-ai-models-api-openapi.yml
- filename: dawnwood-ai-video-api-openapi.yml
  format: yaml
  label: Dawnwood Video API
  slug: dawnwood-ai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dawnwood-ai/openapi/dawnwood-ai-video-api-openapi.yml
authorization_urls: []
description: ''
docs: https://dawnwood.ai/docs/dawnwood-models-api/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Dawnwood Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Dawnwood publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dawnwood API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dawnwood
provider_slug: dawnwood-ai
schemes: []
scope_count: 2
scope_names:
- pipeline
- model_api
scopes:
- description: scopes_supported value advertised by the remote MCP server protected-resource metadata; grants the connected app access to the Dawnwood pipeline tools.
  flows: []
  scope: pipeline
- description: Personal access token scope required by the Dawnwood Models API; a token without it gets 403.
  flows: []
  scope: model_api
slug: dawnwood-ai-scopes
source_filename: dawnwood-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcp.dawnwood.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://dawnwood.ai/docs/dawnwood-models-api/\nscopes:\n- name: pipeline\n  description: scopes_supported value advertised by the remote MCP server protected-resource metadata; grants the\n    connected app access to the Dawnwood pipeline tools.\n  source: https://mcp.dawnwood.ai/.well-known/oauth-protected-resource/mcp\n- name: model_api\n  description: Personal access token scope required by the Dawnwood Models API; a token without it gets 403.\n  source: https://dawnwood.ai/docs/dawnwood-models-api/\n"
source_yaml_url: https://artifacts.apis.io/dawnwood-ai/scopes/dawnwood-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- AI Video
- Video Generation
- Generative AI
- Short Drama
- MCP
- Media Production
- Social publishing
token_bound: false
token_urls: []
---
