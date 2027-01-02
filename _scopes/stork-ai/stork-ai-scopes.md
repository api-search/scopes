---
api_specs:
- filename: stork-ai-live-avatars-api-openapi.yml
  format: yaml
  label: Stork.AI Live Avatars API
  slug: stork-ai-live-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-live-avatars-api-openapi.yml
- filename: stork-ai-singing-video-api-openapi.yml
  format: yaml
  label: Stork.AI Singing Video API
  slug: stork-ai-singing-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-singing-video-api-openapi.yml
- filename: stork-ai-speech-api-openapi.yml
  format: yaml
  label: Stork.AI Speech API
  slug: stork-ai-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-speech-api-openapi.yml
- filename: stork-ai-talking-photo-api-openapi.yml
  format: yaml
  label: Stork.AI Talking Photo API
  slug: stork-ai-talking-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-talking-photo-api-openapi.yml
- filename: stork-ai-uploads-api-openapi.yml
  format: yaml
  label: Stork.AI Uploads API
  slug: stork-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-uploads-api-openapi.yml
- filename: stork-ai-voices-api-openapi.yml
  format: yaml
  label: Stork.AI Voices API
  slug: stork-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stork-ai/openapi/stork-ai-voices-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.stork.ai/mcp/docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Stork.AI Scopes
name_suffix: OAuth Scopes
note: The REST API uses sk_stork_ bearer keys, not OAuth scopes. The only advertised scope is `mcp`.
oauth_evidence: true
overview: 'Stork.AI publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Stork.AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Stork.AI
provider_slug: stork-ai
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the Stork MCP server; searches and page reads are charged to the signed-in user's Stork balance.
  flows: []
  scope: mcp
slug: stork-ai-scopes
source_filename: stork-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.stork.ai/.well-known/oauth-authorization-server\ndocs: https://www.stork.ai/mcp/docs\napplies_to: Stork MCP Server (OAuth-protected resource https://mcp.stork.ai/pro)\nauthorization_server: https://mcp.stork.ai\nscopes:\n- name: mcp\n  description: Access to the Stork MCP server; searches and page reads are charged to the signed-in user's Stork balance.\n  source: https://api.stork.ai/.well-known/oauth-protected-resource (scopes_supported)\nnote: The REST API uses sk_stork_ bearer keys, not OAuth scopes. The only advertised scope is `mcp`.\n"
source_yaml_url: https://artifacts.apis.io/stork-ai/scopes/stork-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- Artificial Intelligence
- Video Generation
- Text-to-Speech
- Talking Avatars
- MCP
- Web Search
- Developer Tools
token_bound: false
token_urls: []
---
