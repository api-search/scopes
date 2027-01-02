---
api_specs:
- filename: postmax-io-automations-api-openapi.yml
  format: yaml
  label: PostMax Automations API
  slug: postmax-io-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-automations-api-openapi.yml
- filename: postmax-io-clipping-jobs-api-openapi.yml
  format: yaml
  label: PostMax Clipping jobs API
  slug: postmax-io-clipping-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-clipping-jobs-api-openapi.yml
- filename: postmax-io-clips-and-media-api-openapi.yml
  format: yaml
  label: PostMax Clips and media API
  slug: postmax-io-clips-and-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-clips-and-media-api-openapi.yml
- filename: postmax-io-posts-api-openapi.yml
  format: yaml
  label: PostMax Posts API
  slug: postmax-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-posts-api-openapi.yml
- filename: postmax-io-webhooks-api-openapi.yml
  format: yaml
  label: PostMax Webhooks API
  slug: postmax-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-webhooks-api-openapi.yml
- filename: postmax-io-workspace-api-openapi.yml
  format: yaml
  label: PostMax Workspace API
  slug: postmax-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postmax-io/openapi/postmax-io-workspace-api-openapi.yml
authorization_urls: []
description: ''
docs: https://postmax.io/developers/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: PostMax Scopes
name_suffix: OAuth Scopes
note: The same permission set applies to REST developer keys (chosen when the key is created, immutable afterwards) and to MCP OAuth connections. The MCP authorization server advertises the first seven in scopes_supported; automations.* are documented but Automations are currently unavailable.
oauth_evidence: true
overview: 'PostMax publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PostMax API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PostMax
provider_slug: postmax-io
schemes: []
scope_count: 9
scope_names:
- workspace.read
- media.read
- clips.read
- clips.process
- posts.read
- posts.prepare
- posts.manage
- automations.read
- automations.manage
scopes:
- description: Its name, time zone, brand styles, which features it can use, and any spending limits you set for it.
  flows: []
  scope: workspace.read
- description: File names, lengths and ready renders.
  flows: []
  scope: media.read
- description: Clip projects, clips, captions and transcripts.
  flows: []
  scope: clips.read
- description: You confirm each paid job’s cost in PostMax. Ongoing budgets are optional and off unless you turn them on.
  flows: []
  scope: clips.process
- description: Whether posts it prepared are scheduled, sending, published or failed.
  flows: []
  scope: posts.read
- description: Drafts of finished clips, with their text and settings, for social accounts connected here. Nothing is scheduled or posted until you review and approve it in PostMax.
  flows: []
  scope: posts.prepare
- description: Change the time of a post you already approved, or cancel it before it starts sending. It can’t change what the post says.
  flows: []
  scope: posts.manage
- description: Their settings and whether they’re on or paused.
  flows: []
  scope: automations.read
- description: Set up, change or resume an Automation only after you approve it in PostMax. It can pause one without asking.
  flows: []
  scope: automations.manage
slug: postmax-io-scopes
source_filename: postmax-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://postmax.io/developers/api\ndocs: https://postmax.io/developers/api\nnote: The same permission set applies to REST developer keys (chosen when the key is created, immutable afterwards) and to MCP OAuth connections. The MCP authorization server advertises the first seven in scopes_supported; automations.* are documented but Automations are currently unavailable.\nscopes:\n- name: workspace.read\n  title: See workspace details and brand styles\n  description: Its name, time zone, brand styles, which features it can use, and any spending limits you set for it.\n  applies_to:\n  - rest-developer-key\n  - mcp-oauth\n- name: media.read\n  title: See videos in your Library\n  description: File names, lengths and ready renders.\n  applies_to:\n  - rest-developer-key\n  - mcp-oauth\n- name: clips.read\n  title: See your clips\n  description: Clip projects, clips, captions and transcripts.\n  applies_to:\n  - rest-developer-key\n\
  \  - mcp-oauth\n- name: clips.process\n  title: Prepare clips and renders\n  description: You confirm each paid job’s cost in PostMax. Ongoing budgets are optional and off unless you turn them on.\n  applies_to:\n  - rest-developer-key\n  - mcp-oauth\n- name: posts.read\n  title: See how its posts are doing\n  description: Whether posts it prepared are scheduled, sending, published or failed.\n  applies_to:\n  - rest-developer-key\n  - mcp-oauth\n- name: posts.prepare\n  title: Prepare draft posts\n  description: Drafts of finished clips, with their text and settings, for social accounts connected here. Nothing is scheduled or posted until you review and approve it in PostMax.\n  applies_to:\n  - rest-developer-key\n  - mcp-oauth\n- name: posts.manage\n  title: Move or cancel approved posts\n  description: Change the time of a post you already approved, or cancel it before it starts sending. It can’t change what the post says.\n  applies_to:\n  - rest-developer-key\n  - mcp-oauth\n- name:\
  \ automations.read\n  title: See your Automations\n  description: Their settings and whether they’re on or paused.\n  applies_to:\n  - rest-developer-key\n- name: automations.manage\n  title: Suggest Automation changes\n  description: Set up, change or resume an Automation only after you approve it in PostMax. It can pause one without asking.\n  applies_to:\n  - rest-developer-key\n"
source_yaml_url: https://artifacts.apis.io/postmax-io/scopes/postmax-io-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Video
- Clipping
- Social Media
- Scheduling
- Content Repurposing
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
