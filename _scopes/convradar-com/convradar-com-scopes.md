---
authorization_urls: []
description: ''
docs: https://convradar.com/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Conversion Radar Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Conversion Radar publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Conversion Radar API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Conversion Radar
provider_slug: convradar-com
schemes: []
scope_count: 2
scope_names:
- read:metrics
- write:hypotheses
scopes:
- description: read GA4 metrics, dimensions, funnel data and traffic breakdowns. Required for every diagnostic tool.
  flows: []
  scope: read:metrics
- description: store and retrieve hypotheses tied to the account so future conversations resume where the last one ended.
  flows: []
  scope: write:hypotheses
slug: convradar-com-scopes
source_filename: convradar-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Conversion Radar OAuth scopes\ngenerated: '2026-11-04'\nmethod: searched\nsource: https://convradar.com/docs/mcp\ndocs: https://convradar.com/docs/mcp\nscopes:\n- name: read:metrics\n  description: read GA4 metrics, dimensions, funnel data and traffic breakdowns. Required for every diagnostic tool.\n- name: write:hypotheses\n  description: store and retrieve hypotheses tied to the account so future conversations resume where the last one ended.\n"
source_yaml_url: https://artifacts.apis.io/convradar-com/scopes/convradar-com-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Analytics
- Google Analytics 4
- MCP
- Conversion Rate Optimization
- E-Commerce
- Benchmarks
- AI Agents
token_bound: false
token_urls: []
---
