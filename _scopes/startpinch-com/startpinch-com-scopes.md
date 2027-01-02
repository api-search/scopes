---
api_specs:
- filename: startpinch-com-audio-video-separation-api-openapi.yml
  format: yaml
  label: Pinch Audio & Video Separation API
  slug: startpinch-com-audio-video-separation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-audio-video-separation-api-openapi.yml
- filename: startpinch-com-karaoke-video-maker-api-openapi.yml
  format: yaml
  label: Pinch Karaoke Video Maker API
  slug: startpinch-com-karaoke-video-maker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-karaoke-video-maker-api-openapi.yml
- filename: startpinch-com-real-time-translation-api-openapi.yml
  format: yaml
  label: Pinch Real-time Translation API
  slug: startpinch-com-real-time-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-real-time-translation-api-openapi.yml
- filename: startpinch-com-silence-filler-remover-api-openapi.yml
  format: yaml
  label: Pinch Silence & Filler Remover API
  slug: startpinch-com-silence-filler-remover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-silence-filler-remover-api-openapi.yml
- filename: startpinch-com-video-dubbing-api-openapi.yml
  format: yaml
  label: Pinch Video Dubbing API
  slug: startpinch-com-video-dubbing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-video-dubbing-api-openapi.yml
- filename: startpinch-com-video-subtitles-api-openapi.yml
  format: yaml
  label: Pinch Video Subtitles API
  slug: startpinch-com-video-subtitles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startpinch-com/openapi/startpinch-com-video-subtitles-api-openapi.yml
authorization_urls: []
description: ''
docs: https://startpinch.com/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Pinch Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Pinch publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pinch API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pinch
provider_slug: startpinch-com
schemes: []
scope_count: 3
scope_names:
- dubbing
- apikeys:write
- live-translation
scopes:
- description: Dub videos and audio — create dubbing jobs, check status, and download results. Jobs are billed to your Pinch wallet.
  flows: []
  scope: dubbing
- description: Manage API keys — create, list, and revoke Pinch API keys on your behalf.
  flows: []
  scope: apikeys:write
- description: Listed in scopes_supported of the authorization server and protected-resource metadata; not described in the docs.
  flows: []
  scope: live-translation
slug: startpinch-com-scopes
source_filename: startpinch-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Pinch OAuth scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://api.startpinch.com/.well-known/oauth-authorization-server\ndocs: https://startpinch.com/docs/mcp\nauthorization_server: https://api.startpinch.com\nscopes:\n- name: dubbing\n  description: Dub videos and audio — create dubbing jobs, check status, and download results. Jobs are billed to your Pinch wallet.\n  source: https://startpinch.com/docs/mcp\n- name: apikeys:write\n  description: Manage API keys — create, list, and revoke Pinch API keys on your behalf.\n  source: https://startpinch.com/docs/mcp\n- name: live-translation\n  description: Listed in scopes_supported of the authorization server and protected-resource metadata; not described in the docs.\n  source: https://api.startpinch.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/startpinch-com/scopes/startpinch-com-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Speech Translation
- Video Dubbing
- Real-Time Translation
- Voice AI
- Audio Processing
- Subtitles
- MCP
token_bound: false
token_urls: []
---
