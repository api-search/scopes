---
authorization_urls: []
description: ''
docs: https://nitroclips.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Nitro Clips Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Nitro Clips publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nitro Clips API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nitro Clips
provider_slug: nitroclips-io
schemes: []
scope_count: 3
scope_names:
- nitroclips:read
- nitroclips:create
- offline_access
scopes:
- description: Read your account balance, videos, clips, transcripts, creations, and download links.
  flows: []
  scope: nitroclips:read
- description: Import/upload videos, render clips, edit projects, and run AI generation/dubbing/cleanup tools.
  flows: []
  scope: nitroclips:create
- description: Listed in scopes_supported of the authorization-server metadata and in the MCP WWW-Authenticate challenge (refresh tokens).
  flows: []
  scope: offline_access
slug: nitroclips-io-scopes
source_filename: nitroclips-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.nitroclips.io/api/auth/.well-known/oauth-authorization-server\n- https://github.com/nitroclips/nitroclips-mcp\ndocs: https://nitroclips.io/mcp/\nscopes:\n- name: nitroclips:read\n  description: Read your account balance, videos, clips, transcripts, creations, and download links.\n- name: nitroclips:create\n  description: Import/upload videos, render clips, edit projects, and run AI generation/dubbing/cleanup tools.\n- name: offline_access\n  description: Listed in scopes_supported of the authorization-server metadata and in the MCP WWW-Authenticate challenge\n    (refresh tokens).\n"
source_yaml_url: https://artifacts.apis.io/nitroclips-io/scopes/nitroclips-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Video
- AI Video Generation
- Video Editing
- Captions
- Dubbing
- MCP
- Creators
- Generative AI
token_bound: false
token_urls: []
---
