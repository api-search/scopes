---
authorization_urls: []
description: ''
docs: https://docs.exploratory.io/en/mcp/server/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Exploratory Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Exploratory publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Exploratory API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Exploratory
provider_slug: exploratory-io
schemes: []
scope_count: 2
scope_names:
- content:read
- page:write
scopes:
- description: Read published content you can view (notes, dashboards, charts, analytics, data, Pages). Granted to browser sign-in and to API keys.
  flows: []
  scope: content:read
- description: Create, update and delete Pages. Browser sign-in only; a connection signed in before Pages were available lacks it and Page write tools return INSUFFICIENT_SCOPE.
  flows: []
  scope: page:write
slug: exploratory-io-scopes
source_filename: exploratory-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.exploratory.io/en/mcp/server/auth.md\ndocs: https://docs.exploratory.io/en/mcp/server/auth.md\nscopes:\n- name: content:read\n  description: Read published content you can view (notes, dashboards, charts, analytics, data, Pages). Granted to browser sign-in and to API keys.\n- name: page:write\n  description: Create, update and delete Pages. Browser sign-in only; a connection signed in before Pages were available lacks it and Page write tools return INSUFFICIENT_SCOPE.\n"
source_yaml_url: https://artifacts.apis.io/exploratory-io/scopes/exploratory-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Data Analytics
- Data Visualization
- Business Intelligence
- R
- MCP
- CLI
- AI Agents
token_bound: false
token_urls: []
---
