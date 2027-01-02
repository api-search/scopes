---
api_specs:
- filename: athenous-io-public-api-v1-api-openapi.yml
  format: yaml
  label: Athenous Public API v1 API
  slug: athenous-io-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenous-io/openapi/athenous-io-public-api-v1-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developers.athenous.io/v1.html
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Athenous Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to workspace-bound API keys (not declared as oauth2 in the OpenAPI); each scope also needs the listed minimum workspace role. MCP OAuth grants map to these scopes as listed under grants.
oauth_evidence: true
overview: 'Athenous publishes 23 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Athenous API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Athenous
provider_slug: athenous-io
schemes: []
scope_count: 23
scope_names:
- posts:read
- posts:write
- posts:publish
- campaigns:read
- campaigns:write
- campaigns:manage_budget
- workspace:read
- workspace:write
- automations:read
- automations:write
- automations:execute
- inbox:read
- inbox:write
- inbox:reply
- connections:read
- connections:manage
- content:generate
- spy:read
- spy:analyze
- spy:write
- spy:monitor
- mcp:read
- mcp:write
scopes:
- description: List and read posts, read publications, and search stock photos.
  flows: []
  scope: posts:read
- description: Create, update, and delete drafts, and upload media.
  flows: []
  scope: posts:write
- description: Publish a draft or a scheduled post.
  flows: []
  scope: posts:publish
- description: List and read campaigns, and search YouTube trends.
  flows: []
  scope: campaigns:read
- description: Create and update campaign drafts. The update cannot set status .
  flows: []
  scope: campaigns:write
- description: Publish or approve a campaign, and send budget_allocation .
  flows: []
  scope: campaigns:manage_budget
- description: Read the workspace this key belongs to, its members, and its invitations.
  flows: []
  scope: workspace:read
- description: Rename that workspace, and manage its members and invitations.
  flows: []
  scope: workspace:write
- description: List rules, runs, the feed, and capabilities.
  flows: []
  scope: automations:read
- description: Create and edit rule drafts. A draft stays disabled.
  flows: []
  scope: automations:write
- description: Enable, disable, test, or trigger a rule.
  flows: []
  scope: automations:execute
- description: List inbox items, stats, and saved replies.
  flows: []
  scope: inbox:read
- description: Update an item, save a note, manage saved replies, and sync.
  flows: []
  scope: inbox:write
- description: Send a reply on a connected profile.
  flows: []
  scope: inbox:reply
- description: List connections. The response has no access token.
  flows: []
  scope: connections:read
- description: Create, rename, test, sync, disconnect, and delete a connection.
  flows: []
  scope: connections:manage
- description: Lab AI on /v1/content (generate, repurpose, hashtags, SEO, landing page, calendar).
  flows: []
  scope: content:generate
- description: List and read saved Spy analyses, watchlists, and watchlist activity.
  flows: []
  scope: spy:read
- description: Analyze a public URL or landing page. Saving also needs spy:write .
  flows: []
  scope: spy:analyze
- description: Save a Spy analysis into the bound workspace.
  flows: []
  scope: spy:write
- description: Create watchlists and check public URLs.
  flows: []
  scope: spy:monitor
- description: 'MCP OAuth grant: every *:read scope on /v1.'
  flows: []
  scope: mcp:read
- description: 'MCP OAuth grant: the read scopes plus posts:write , campaigns:write , automations:write , inbox:write.'
  flows: []
  scope: mcp:write
slug: athenous-io-scopes
source_filename: athenous-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.athenous.io/v1.html\ndocs: https://developers.athenous.io/v1.html\nnote: Scopes are attached to workspace-bound API keys (not declared as oauth2 in the OpenAPI); each scope also needs the listed minimum workspace role. MCP OAuth grants map to these scopes as listed under grants.\nscopes:\n- name: posts:read\n  min_role: Viewer\n  description: List and read posts, read publications, and search stock photos.\n  credential: api-key\n- name: posts:write\n  min_role: Member\n  description: Create, update, and delete drafts, and upload media.\n  credential: api-key\n- name: posts:publish\n  min_role: Member\n  description: Publish a draft or a scheduled post.\n  credential: api-key\n- name: campaigns:read\n  min_role: Viewer\n  description: List and read campaigns, and search YouTube trends.\n  credential: api-key\n- name: campaigns:write\n  min_role: Member\n  description: Create and update campaign drafts. The\
  \ update cannot set status .\n  credential: api-key\n- name: campaigns:manage_budget\n  min_role: Admin\n  description: Publish or approve a campaign, and send budget_allocation .\n  credential: api-key\n- name: workspace:read\n  min_role: Viewer\n  description: Read the workspace this key belongs to, its members, and its invitations.\n  credential: api-key\n- name: workspace:write\n  min_role: Admin\n  description: Rename that workspace, and manage its members and invitations.\n  credential: api-key\n- name: automations:read\n  min_role: Viewer\n  description: List rules, runs, the feed, and capabilities.\n  credential: api-key\n- name: automations:write\n  min_role: Member\n  description: Create and edit rule drafts. A draft stays disabled.\n  credential: api-key\n- name: automations:execute\n  min_role: Member\n  description: Enable, disable, test, or trigger a rule.\n  credential: api-key\n- name: inbox:read\n  min_role: Viewer\n  description: List inbox items, stats, and saved replies.\n\
  \  credential: api-key\n- name: inbox:write\n  min_role: Member\n  description: Update an item, save a note, manage saved replies, and sync.\n  credential: api-key\n- name: inbox:reply\n  min_role: Member\n  description: Send a reply on a connected profile.\n  credential: api-key\n- name: connections:read\n  min_role: Viewer\n  description: List connections. The response has no access token.\n  credential: api-key\n- name: connections:manage\n  min_role: Admin\n  description: Create, rename, test, sync, disconnect, and delete a connection.\n  credential: api-key\n- name: content:generate\n  min_role: Member\n  description: Lab AI on /v1/content (generate, repurpose, hashtags, SEO, landing page, calendar).\n  credential: api-key\n- name: spy:read\n  min_role: Viewer\n  description: List and read saved Spy analyses, watchlists, and watchlist activity.\n  credential: api-key\n- name: spy:analyze\n  min_role: Member\n  description: Analyze a public URL or landing page. Saving also needs spy:write\
  \ .\n  credential: api-key\n- name: spy:write\n  min_role: Member\n  description: Save a Spy analysis into the bound workspace.\n  credential: api-key\n- name: spy:monitor\n  min_role: Member\n  description: Create watchlists and check public URLs.\n  credential: api-key\n- name: mcp:read\n  description: 'MCP OAuth grant: every *:read scope on /v1.'\n  credential: mcp-oauth\n- name: mcp:write\n  description: 'MCP OAuth grant: the read scopes plus posts:write , campaigns:write , automations:write , inbox:write.'\n  credential: mcp-oauth\n"
source_yaml_url: https://artifacts.apis.io/athenous-io/scopes/athenous-io-scopes.yml
summary_line: 23 scopes
tags:
- Company
- Marketing
- Social Media
- Advertising
- Marketing Automation
- Agencies
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
