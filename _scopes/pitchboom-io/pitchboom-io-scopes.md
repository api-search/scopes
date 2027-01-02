---
authorization_urls: []
description: ''
docs: https://pitchboom.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: pitchboom Scopes
name_suffix: OAuth Scopes
note: Permissions are chosen when creating an API key or approving an OAuth app; the docs name them as presets and permission labels, not as wire scope strings.
oauth_evidence: true
overview: 'pitchboom publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the pitchboom API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: pitchboom
provider_slug: pitchboom-io
schemes: []
scope_count: 3
scope_names:
- Read
- Prepare & edit
- Spend credits
scopes:
- description: List and inspect projects, videos, jobs and credits. Nothing changes.
  flows: []
  scope: Read
- description: Prepare quotes, edit storyboards and drafts, analyse URLs, cancel jobs, request variants, edit videos.
  flows: []
  scope: Prepare & edit
- description: Spend credits after you confirm a quote (confirm_operation, approve_storyboard).
  flows: []
  scope: Spend credits
slug: pitchboom-io-scopes
source_filename: pitchboom-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: searched

  source: https://raw.githubusercontent.com/arseneHuot/pitchboom/main/README.md

  docs: https://pitchboom.io/docs/mcp

  note: Permissions are chosen when creating an API key or approving an OAuth app; the docs name them as presets and permission labels, not as wire scope strings.

  scopes:

  - {name: Read, description: ''List and inspect projects, videos, jobs and credits. Nothing changes.''}

  - {name: Prepare & edit, description: ''Prepare quotes, edit storyboards and drafts, analyse URLs, cancel jobs, request variants, edit videos.''}

  - {name: Spend credits, description: ''Spend credits after you confirm a quote (confirm_operation, approve_storyboard).''}

  presets:

  - {name: Full access, permissions: [Read, Prepare & edit, Spend credits]}

  - {name: No spending, permissions: [Read, Prepare & edit]}

  - {name: Read only, permissions: [Read]}

  '
source_yaml_url: https://artifacts.apis.io/pitchboom-io/scopes/pitchboom-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- AI Video
- Video Generation
- Advertising
- Marketing
- Motion Graphics
- MCP
token_bound: false
token_urls: []
---
