---
api_specs:
- filename: captionpro-io-mcp-api-openapi.yml
  format: yaml
  label: CaptionPro MCP API
  slug: captionpro-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/captionpro-io/openapi/captionpro-io-mcp-api-openapi.yml
authorization_urls: []
description: ''
docs: https://captionpro.io/docs/permissions.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: CaptionPro Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CaptionPro publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CaptionPro API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CaptionPro
provider_slug: captionpro-io
schemes: []
scope_count: 3
scope_names:
- media:read
- media:write
- offline_access
scopes:
- description: reads the account, videos, transcripts and exports.
  flows: []
  scope: media:read
- description: uploads, transcribes, edits, styles and exports.
  flows: []
  scope: media:write
- description: Listed in the authorization server's scopes_supported (refresh tokens); not described on the docs pages.
  flows: []
  scope: offline_access
slug: captionpro-io-scopes
source_filename: captionpro-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://captionpro.io/docs/permissions.md\ndocs: https://captionpro.io/docs/permissions.md\ndiscovery: https://captionpro.io/.well-known/oauth-protected-resource\nscopes:\n- name: media:read\n  description: reads the account, videos, transcripts and exports.\n  tools: [get_account, list_videos, get_video, get_transcript, list_styles, get_export]\n- name: media:write\n  description: uploads, transcribes, edits, styles and exports.\n  tools: [create_upload, show_upload_box, get_upload_urls, complete_upload, transcribe, edit_transcript, import_captions, set_style, start_export]\n- name: offline_access\n  description: Listed in the authorization server's scopes_supported (refresh tokens); not described on the docs pages.\n  source: https://captionpro.io/.well-known/oauth-authorization-server/api/auth\n"
source_yaml_url: https://artifacts.apis.io/captionpro-io/scopes/captionpro-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Captions
- Subtitles
- Video
- Speech-to-Text
- Transcription
- MCP
- AI Agents
token_bound: false
token_urls: []
---
