---
authorization_urls: []
description: ''
docs: https://docs.getunbound.ai/cli/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Unbound Scopes
name_suffix: OAuth Scopes
note: These are the documented permission areas and levels for Unbound API tokens (scoped `unbound login --permissions` and Settings → API Tokens), not OAuth scope strings. The MCP server's OAuth flow documents no scopes; it grants read-only access to Analytics data. An area left out gets `none`; Logs has no edit level. Alternatively a token may carry a console role (`admin`, `analytics-viewer`, `manager`, or a custom role).
oauth_evidence: true
overview: 'Unbound publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Unbound API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Unbound
provider_slug: getunbound-ai
schemes: []
scope_count: 4
scope_names:
- analytics
- logs
- policies
- configuration
scopes:
- description: ''
  flows: []
  scope: analytics
- description: Logs are read-only for every role and token; logged content stays hidden without Logs · View.
  flows: []
  scope: logs
- description: ''
  flows: []
  scope: policies
- description: ''
  flows: []
  scope: configuration
slug: getunbound-ai-scopes
source_filename: getunbound-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.getunbound.ai/cli/authentication\ndocs: https://docs.getunbound.ai/cli/authentication\nnote: These are the documented permission areas and levels for Unbound API tokens (scoped `unbound login --permissions` and Settings → API Tokens), not OAuth scope strings. The MCP server's OAuth flow documents no scopes; it grants read-only access to Analytics data. An area left out gets `none`; Logs has no edit level. Alternatively a token may carry a console role (`admin`, `analytics-viewer`, `manager`, or a custom role).\nscopes:\n- name: analytics\n  levels: [none, view, edit]\n  example: analytics=view\n- name: logs\n  levels: [none, view]\n  description: Logs are read-only for every role and token; logged content stays hidden without Logs · View.\n- name: policies\n  levels: [none, view, edit]\n- name: configuration\n  levels: [none, view, edit]\n"
source_yaml_url: https://artifacts.apis.io/getunbound-ai/scopes/getunbound-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI Governance
- AI Security
- AI Coding Agents
- AI Gateway
- Policy Enforcement
- Observability
- CLI
token_bound: false
token_urls: []
---
