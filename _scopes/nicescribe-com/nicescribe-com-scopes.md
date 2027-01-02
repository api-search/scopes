---
authorization_urls: []
description: ''
docs: https://nicescribe.com/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: NiceScribe Scopes
name_suffix: OAuth Scopes
note: Descriptions for openid/profile/email/offline_access are their standard meanings; the docs list them without descriptions.
oauth_evidence: true
overview: 'NiceScribe publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the NiceScribe API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: NiceScribe
provider_slug: nicescribe-com
schemes: []
scope_count: 6
scope_names:
- openid
- profile
- email
- offline_access
- transcripts:read
- transcripts:create
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Basic profile.
  flows: []
  scope: profile
- description: Email address.
  flows: []
  scope: email
- description: Refresh tokens.
  flows: []
  scope: offline_access
- description: List, search, and read transcripts the user already owns. Granted to all MCP clients.
  flows: []
  scope: transcripts:read
- description: Start new transcriptions from public links (and chat audio/video attachments in ChatGPT); counts toward the plan's transcription quota. Granted only to verified MCP hosts (ChatGPT, Claude) on /api/mcp and enabled official apps; requests from unverified clients are narrowed to read-only.
  flows: []
  scope: transcripts:create
slug: nicescribe-com-scopes
source_filename: nicescribe-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://nicescribe.com/docs/authentication\ndocs: https://nicescribe.com/docs/authentication\nscheme: OAuth 2.1 (issuer https://nicescribe.com/api/auth)\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile.\n- name: email\n  description: Email address.\n- name: offline_access\n  description: Refresh tokens.\n- name: transcripts:read\n  description: List, search, and read transcripts the user already owns. Granted to all MCP clients.\n- name: transcripts:create\n  description: Start new transcriptions from public links (and chat audio/video attachments in ChatGPT); counts toward the plan's transcription quota. Granted only to verified MCP hosts (ChatGPT, Claude) on /api/mcp and enabled official apps; requests from unverified clients are narrowed to read-only.\nnote: Descriptions for openid/profile/email/offline_access are their standard meanings; the docs list them without\
  \ descriptions.\n"
source_yaml_url: https://artifacts.apis.io/nicescribe-com/scopes/nicescribe-com-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Transcription
- Speech-to-Text
- Audio
- Video
- Subtitles
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
