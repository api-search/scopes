---
authorization_urls: []
description: ''
docs: https://videotoanime.ai/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: VideoToAnime Scopes
name_suffix: OAuth Scopes
note: The 401 challenge from https://videotoanime.ai/mcp requests scope="openid profile email". No product-level permission scopes are published.
oauth_evidence: true
overview: 'VideoToAnime publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the VideoToAnime API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: VideoToAnime
provider_slug: videotoanime-ai
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
slug: videotoanime-ai-scopes
source_filename: videotoanime-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: VideoToAnime OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://videotoanime.ai/.well-known/oauth-protected-resource\ndocs: https://videotoanime.ai/mcp-server\nscopes:\n- name: openid\n  source: scopes_supported in oauth-protected-resource and oauth-authorization-server metadata\n- name: profile\n  source: scopes_supported in oauth-protected-resource and oauth-authorization-server metadata\n- name: email\n  source: scopes_supported in oauth-protected-resource and oauth-authorization-server metadata\n- name: offline_access\n  source: scopes_supported in oauth-protected-resource and oauth-authorization-server metadata\nnote: The 401 challenge from https://videotoanime.ai/mcp requests scope=\"openid profile email\". No product-level\n  permission scopes are published.\n"
source_yaml_url: https://artifacts.apis.io/videotoanime-ai/scopes/videotoanime-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Video Generation
- Anime
- Generative AI
- Image Generation
- AI Video
- MCP
- Creative Tools
token_bound: false
token_urls: []
---
