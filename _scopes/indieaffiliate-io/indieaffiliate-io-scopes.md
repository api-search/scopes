---
authorization_urls: []
description: ''
docs: https://indieaffiliate.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Indie Affiliate Scopes
name_suffix: OAuth Scopes
note: Scope-to-tool mapping is inferred from the docs' descriptions; the provider does not publish an explicit mapping. "If the app was connected before this was possible, it needs one more permission. Connect it again and choose Allow." (https://indieaffiliate.io/mcp.md)
oauth_evidence: true
overview: 'Indie Affiliate publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Indie Affiliate API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Indie Affiliate
provider_slug: indieaffiliate-io
schemes: []
scope_count: 4
scope_names:
- programs:read
- programs:write
- interviews:write
- offline_access
scopes:
- description: Listed in scopes_supported. Per the docs the owner server can read the owner's programs and their views and clicks (get_my_programs, get_program_stats, get_draft).
  flows: []
  scope: programs:read
- description: Listed in scopes_supported. Per the docs it covers importing a program into a private draft, editing it and sending it for review (import_program, update_draft, submit_program); it cannot publish or change a live program.
  flows: []
  scope: programs:write
- description: Listed in scopes_supported. Per the docs it covers filling in a founder interview (start_interview, save_interview, check_interview_link).
  flows: []
  scope: interviews:write
- description: Listed in the authorization server's scopes_supported (refresh tokens); not in the protected resource's list.
  flows: []
  scope: offline_access
slug: indieaffiliate-io-scopes
source_filename: indieaffiliate-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Indie Affiliate OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://indieaffiliate.io/.well-known/oauth-authorization-server\ndocs: https://indieaffiliate.io/mcp-server\napplies_to: https://indieaffiliate.io/mcp/owner\nscopes:\n- name: programs:read\n  description: Listed in scopes_supported. Per the docs the owner server can read the owner's programs and their views and clicks (get_my_programs, get_program_stats, get_draft).\n- name: programs:write\n  description: Listed in scopes_supported. Per the docs it covers importing a program into a private draft, editing it and sending it for review (import_program, update_draft, submit_program); it cannot publish or change a live program.\n- name: interviews:write\n  description: Listed in scopes_supported. Per the docs it covers filling in a founder interview (start_interview, save_interview, check_interview_link).\n- name: offline_access\n  description: Listed in the authorization server's scopes_supported\
  \ (refresh tokens); not in the protected resource's list.\nnote: Scope-to-tool mapping is inferred from the docs' descriptions; the provider does not publish an explicit mapping. \"If the app was connected before this was possible, it needs one more permission. Connect it again and choose Allow.\" (https://indieaffiliate.io/mcp.md)\n"
source_yaml_url: https://artifacts.apis.io/indieaffiliate-io/scopes/indieaffiliate-io-scopes.yml
summary_line: 4 scopes
tags:
- Affiliate Marketing
- Affiliate Programs
- Directory
- Indie Software
- Software-as-a-Service
- MCP
- Creator Economy
token_bound: false
token_urls: []
---
