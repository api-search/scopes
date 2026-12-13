---
authorization_urls: []
description: ''
docs: https://github.com/artificial-societies/radiant-claude-plugin#readme
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Artificial Societies Scopes
name_suffix: OAuth Scopes
note: The OAuth scopes are identity scopes only; tool access is decided by the organisation-level AI assistants permission level, as the README documents.
oauth_evidence: true
overview: 'Artificial Societies publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Artificial Societies API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Artificial Societies
provider_slug: artificial-societies
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (scopes_supported on signin.societies.ai).
  flows: []
  scope: openid
- description: Basic profile claims (scopes_supported).
  flows: []
  scope: profile
- description: Email claim (scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens (scopes_supported).
  flows: []
  scope: offline_access
slug: artificial-societies-scopes
source_filename: artificial-societies-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://mcp.societies.ai/.well-known/oauth-authorization-server\ndocs: https://github.com/artificial-societies/radiant-claude-plugin#readme\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported on signin.societies.ai).\n- name: profile\n  description: Basic profile claims (scopes_supported).\n- name: email\n  description: Email claim (scopes_supported).\n- name: offline_access\n  description: Refresh tokens (scopes_supported).\npermission_levels:\n- name: Read research\n  description: your assistant can search and read projects, surveys, focus groups and interviews.\n  granted_by: organisation admin in Radiant Settings > AI assistants (not an OAuth scope)\n- name: Read and run research\n  description: your assistant can also draft surveys and focus groups, interview personas, and run surveys and focus\n    groups.\n  granted_by: organisation admin in Radiant Settings > AI assistants (not an OAuth\
  \ scope)\nnote: The OAuth scopes are identity scopes only; tool access is decided by the organisation-level AI assistants\n  permission level, as the README documents.\n"
source_yaml_url: https://artifacts.apis.io/artificial-societies/scopes/artificial-societies-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Market Research
- Synthetic Personas
- Simulation
- Surveys
- MCP
token_bound: false
token_urls: []
---
