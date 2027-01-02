---
authorization_urls: []
description: ''
docs: https://www.media-pilot.io/docs/mcp#permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: MediaPilot Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'MediaPilot publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MediaPilot API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MediaPilot
provider_slug: media-pilot-io
schemes: []
scope_count: 4
scope_names:
- read
- draft
- schedule
- publish
scopes:
- description: 'Connected accounts, posts, analytics, topics, comments and the credit balance. Always on: without it no other tool can find a workspace.'
  flows: []
  scope: read
- description: Create and edit drafts and suggest comment replies. Uses credits from your plan, the same as in the app. Nothing leaves MediaPilot.
  flows: []
  scope: draft
- description: Schedule a draft for a time. You can still edit or remove it in MediaPilot before it goes out.
  flows: []
  scope: schedule
- description: Post without anyone reviewing it in MediaPilot first. A published post cannot be taken back.
  flows: []
  scope: publish
slug: media-pilot-io-scopes
source_filename: media-pilot-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://mcp.media-pilot.io/.well-known/oauth-protected-resource\n- https://www.media-pilot.io/docs/mcp\ndocs: https://www.media-pilot.io/docs/mcp#permissions\nname: MediaPilot OAuth scopes\nscopes:\n- name: read\n  label: Read your posts and results\n  description: 'Connected accounts, posts, analytics, topics, comments and the credit balance. Always on: without\n    it no other tool can find a workspace.'\n- name: draft\n  label: Write drafts and suggest topics\n  description: Create and edit drafts and suggest comment replies. Uses credits from your plan, the same as in the\n    app. Nothing leaves MediaPilot.\n- name: schedule\n  label: Put posts in your calendar\n  description: Schedule a draft for a time. You can still edit or remove it in MediaPilot before it goes out.\n- name: publish\n  label: Publish to LinkedIn immediately\n  description: Post without anyone reviewing it in MediaPilot first. A published post cannot\
  \ be taken back.\n"
source_yaml_url: https://artifacts.apis.io/media-pilot-io/scopes/media-pilot-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- LinkedIn
- Social Media
- Content Marketing
- Artificial Intelligence
- MCP
- Scheduling
token_bound: false
token_urls: []
---
