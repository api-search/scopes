---
api_specs:
- filename: acemusic-ai-dl-api-openapi.yml
  format: yaml
  label: ACE Music Dl API
  slug: acemusic-ai-dl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-dl-api-openapi.yml
- filename: acemusic-ai-guide-api-openapi.yml
  format: yaml
  label: ACE Music Guide API
  slug: acemusic-ai-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-guide-api-openapi.yml
- filename: acemusic-ai-tasks-api-openapi.yml
  format: yaml
  label: ACE Music Tasks API
  slug: acemusic-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-tasks-api-openapi.yml
- filename: acemusic-ai-uploads-api-openapi.yml
  format: yaml
  label: ACE Music Uploads API
  slug: acemusic-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-uploads-api-openapi.yml
authorization_urls: []
description: ''
docs: https://acemusic.ai/help/articles/connect-ace-music-to-your-ai-assistant/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: ACE Music Scopes
name_suffix: OAuth Scopes
note: Scopes are published in the MCP server's protected-resource metadata and the authorization server metadata (scopes_supported). The REST API uses API keys and declares no OAuth scopes. No scope descriptions are published.
oauth_evidence: true
overview: 'ACE Music publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ACE Music API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ACE Music
provider_slug: acemusic-ai
schemes: []
scope_count: 2
scope_names:
- songs:read
- songs:create
scopes:
- description: ''
  flows: []
  scope: songs:read
- description: ''
  flows: []
  scope: songs:create
slug: acemusic-ai-scopes
source_filename: acemusic-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: ACE Music OAuth scopes\ngenerated: '2026-12-30'\nmethod: probed\nsource: https://acemusic.ai/.well-known/oauth-protected-resource\ndocs: https://acemusic.ai/help/articles/connect-ace-music-to-your-ai-assistant/\nsurface: ACE Music MCP (https://acemusic.ai/mcp)\nauthorization_server: https://acemusic.ai\nnote: Scopes are published in the MCP server's protected-resource metadata and the authorization server metadata (scopes_supported). The REST API uses API keys and declares no OAuth scopes. No scope descriptions are published.\nscopes:\n- name: songs:read\n  description: null\n  sources:\n  - https://acemusic.ai/.well-known/oauth-protected-resource\n  - https://acemusic.ai/.well-known/oauth-authorization-server\n- name: songs:create\n  description: null\n  sources:\n  - https://acemusic.ai/.well-known/oauth-protected-resource\n  - https://acemusic.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/acemusic-ai/scopes/acemusic-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Music
- Generative AI
- Audio
- Music Generation
- Transcription
- MCP
- AI
token_bound: false
token_urls: []
---
