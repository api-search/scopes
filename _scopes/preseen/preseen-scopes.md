---
authorization_urls: []
description: ''
docs: https://preseen.com/connectors
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Preseen Scopes
name_suffix: OAuth Scopes
note: Descriptions copied verbatim from the AI connector guide; the scope list matches scopes_supported in both served OAuth metadata documents.
oauth_evidence: true
overview: 'Preseen publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Preseen API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Preseen
provider_slug: preseen
schemes: []
scope_count: 4
scope_names:
- forecasts:read
- forecasts:write
- questions:read
- questions:write
scopes:
- description: reads tasks, results, and schedules.
  flows: []
  scope: forecasts:read
- description: starts or cancels paid runs and manages schedules.
  flows: []
  scope: forecasts:write
- description: identifies readable question data.
  flows: []
  scope: questions:read
- description: structures forecast questions with AI.
  flows: []
  scope: questions:write
slug: preseen-scopes
source_filename: preseen-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n  - https://preseen.com/connectors\n  - https://preseen.com/.well-known/oauth-protected-resource\n  - https://preseen.com/.well-known/oauth-authorization-server\ndocs: https://preseen.com/connectors\napplies_to: https://preseen.com/api/v1/mcp/\nscopes:\n  - name: forecasts:read\n    description: reads tasks, results, and schedules.\n  - name: forecasts:write\n    description: starts or cancels paid runs and manages schedules.\n  - name: questions:read\n    description: identifies readable question data.\n  - name: questions:write\n    description: structures forecast questions with AI.\nnote: Descriptions copied verbatim from the AI connector guide; the scope list matches scopes_supported in both served OAuth metadata documents.\n"
source_yaml_url: https://artifacts.apis.io/preseen/scopes/preseen-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Forecasting
- Predictions
- Decision Intelligence
- MCP
- Y Combinator
token_bound: false
token_urls: []
---
