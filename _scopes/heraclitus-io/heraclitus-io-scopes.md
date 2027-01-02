---
authorization_urls: []
description: ''
docs: https://docs.heraclitus.io/setup/other-mcp-clients.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Heraclitus Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Heraclitus publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Heraclitus API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Heraclitus
provider_slug: heraclitus-io
schemes: []
scope_count: 6
scope_names:
- posts:draft
- posts:publish
- openid
- profile
- email
- offline_access
scopes:
- description: Call draft_announcement and read your products, voice and recent posts.
  flows: []
  scope: posts:draft
- description: Call post, which publishes waiting drafts.
  flows: []
  scope: posts:publish
- description: OpenID Connect sign-in (listed in scopes_supported).
  flows: []
  scope: openid
- description: Profile claims (listed in scopes_supported).
  flows: []
  scope: profile
- description: Email claim (listed in scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens (listed in scopes_supported).
  flows: []
  scope: offline_access
slug: heraclitus-io-scopes
source_filename: heraclitus-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://mcp.heraclitus.io/.well-known/oauth-protected-resource\n- https://docs.heraclitus.io/setup/other-mcp-clients.md\ndocs: https://docs.heraclitus.io/setup/other-mcp-clients.md\nscopes:\n- name: posts:draft\n  label: Draft posts\n  description: Call draft_announcement and read your products, voice and recent posts.\n- name: posts:publish\n  label: Publish posts\n  description: Call post, which publishes waiting drafts.\n- name: openid\n  description: OpenID Connect sign-in (listed in scopes_supported).\n- name: profile\n  description: Profile claims (listed in scopes_supported).\n- name: email\n  description: Email claim (listed in scopes_supported).\n- name: offline_access\n  description: Refresh tokens (listed in scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/heraclitus-io/scopes/heraclitus-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Social Media
- Developer Tools
- MCP
- Release Announcements
- AI Agents
- Marketing Automation
token_bound: false
token_urls: []
---
