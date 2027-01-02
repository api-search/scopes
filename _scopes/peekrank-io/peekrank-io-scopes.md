---
api_specs:
- filename: peekrank-io-openapi-generated.yml
  format: yaml
  label: PeekRank REST API
  slug: peekrank-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peekrank-io/openapi/_ae-authored/peekrank-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.peekrank.io/ai/access/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: PeekRank Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'PeekRank publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PeekRank API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PeekRank
provider_slug: peekrank-io
schemes: []
scope_count: 4
scope_names:
- peekrank:read
- peekrank:run
- peekrank:manage
- offline_access
scopes:
- description: 'Free tools: read what PeekRank already stored.'
  flows: []
  scope: peekrank:read
- description: Billed and set-up tools (create projects, add keywords, set up Prompt Tracking, fetch fresh data).
  flows: []
  scope: peekrank:run
- description: 'Workspace management: team, share links, report branding, revoking connections (owners/admins who ticked "Also manage the workspace").'
  flows: []
  scope: peekrank:manage
- description: Refresh tokens; a connection renews itself while used.
  flows: []
  scope: offline_access
slug: peekrank-io-scopes
source_filename: peekrank-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://app.peekrank.io/.well-known/oauth-authorization-server\ndocs: https://docs.peekrank.io/ai/access/\nscopes:\n- name: peekrank:read\n  description: 'Free tools: read what PeekRank already stored.'\n  tools:\n  - get_started\n  - get_seo_snapshot\n  - find\n  - list_runs\n  - get_run\n  - list_projects\n  - get_domain_metrics\n  - get_project\n  - whats_changed\n  - get_keyword_history\n  - diagnose_keyword\n  - get_site_audit\n  - get_ai_visibility\n  - get_ai_answer\n  - get_ai_sources\n  - get_ai_overviews\n  - get_workspace\n  - get_budget\n  - get_spending\n  - get_rewards\n  - list_connections\n  - get_security_log\n- name: peekrank:run\n  description: Billed and set-up tools (create projects, add keywords, set up Prompt Tracking, fetch fresh data).\n  tools:\n  - send_feedback\n  - create_project\n  - archive_project\n  - refresh_domain_metrics\n  - add_keywords\n  - remove_keywords\n  - scan_keyword\n  - check_rankings\n\
  \  - fetch_keyword_metrics\n  - backfill_keyword_history\n  - keyword_research\n  - keyword_lookup\n  - load_ai_demand\n  - domain_overview\n  - fetch_domain_keywords\n  - load_domain_history\n  - backlink_overview\n  - load_backlinks\n  - backlink_gap\n  - competitor_gap\n  - start_site_audit\n  - set_up_prompt_tracking\n  - archive_prompts\n  - check_ai_prompts\n  - ai_topic_sources\n  - create_top_up_link\n- name: peekrank:manage\n  description: 'Workspace management: team, share links, report branding, revoking connections (owners/admins who ticked \"Also manage the workspace\").'\n  tools:\n  - share_link\n  - set_report_branding\n  - manage_team\n  - revoke_connection\n- name: offline_access\n  description: Refresh tokens; a connection renews itself while used.\n  tools: []\n"
source_yaml_url: https://artifacts.apis.io/peekrank-io/scopes/peekrank-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- SEO
- Rank Tracking
- Keyword Research
- Backlinks
- AI Visibility
- MCP
- Marketing
token_bound: false
token_urls: []
---
