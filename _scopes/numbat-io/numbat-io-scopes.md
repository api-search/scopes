---
authorization_urls: []
description: ''
docs: https://numbat.io/docs/integrations/ai-assistants#what-a-connection-can-read
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Numbat Scopes
name_suffix: OAuth Scopes
note: Access is read-only. A connection or key can narrow what a workspace membership allows, never widen it.
oauth_evidence: true
overview: 'Numbat publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Numbat API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Numbat
provider_slug: numbat-io
schemes: []
scope_count: 2
scope_names:
- analytics:read
- visitors:read
scopes:
- description: ''
  flows: []
  scope: analytics:read
- description: ''
  flows: []
  scope: visitors:read
slug: numbat-io-scopes
source_filename: numbat-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://numbat.io/docs/integrations/ai-assistants.md\ndocs: https://numbat.io/docs/integrations/ai-assistants#what-a-connection-can-read\nnote: \"Access is read-only. A connection or key can narrow what a workspace membership allows, never widen it.\"\nscopes:\n- name: analytics:read\n  shown_as: Traffic figures and findings\n  tools: [list_properties, describe_schema, query, get_findings, what_changed, get_paths_to_goal, get_ad_signals, get_crm_status, get_install_status, get_install_instructions, get_setup_checklist, get_help]\n- name: visitors:read\n  shown_as: Visitor and visit lists\n  tools: [list_visitors, get_visitor_sessions, list_promising_visitors]\n"
source_yaml_url: https://artifacts.apis.io/numbat-io/scopes/numbat-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Advertising
- Analytics
- Attribution
- B2B Marketing
- Conversion Tracking
- Model Context Protocol
token_bound: false
token_urls: []
---
