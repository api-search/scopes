---
authorization_urls: []
description: ''
docs: https://nocrumbs.io/docs/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: NOCRUMBS Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'NOCRUMBS publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the NOCRUMBS API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: NOCRUMBS
provider_slug: nocrumbs-io
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: Reads stats, goals, and funnels (the "Read only" access level; requested by default in the WWW-Authenticate challenge).
  flows: []
  scope: read
- description: Also creates and deletes goals and funnels (the "Read and change" access level). Cannot change site settings, members, or billing.
  flows: []
  scope: write
slug: nocrumbs-io-scopes
source_filename: nocrumbs-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.nocrumbs.io/.well-known/oauth-protected-resource/mcp\ndocs: https://nocrumbs.io/docs/mcp/\nscopes:\n- name: read\n  description: Reads stats, goals, and funnels (the \"Read only\" access level; requested by default in the WWW-Authenticate challenge).\n- name: write\n  description: Also creates and deletes goals and funnels (the \"Read and change\" access level). Cannot change site settings, members, or billing.\n"
source_yaml_url: https://artifacts.apis.io/nocrumbs-io/scopes/nocrumbs-io-scopes.yml
summary_line: 2 scopes
tags:
- Analytics
- Web Analytics
- Privacy
- Cookieless
- MCP
- AI Tools
- Company
token_bound: false
token_urls: []
---
