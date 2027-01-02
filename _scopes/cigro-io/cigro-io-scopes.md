---
authorization_urls: []
description: ''
docs: https://www.cigro.io/en/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Cigro Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Cigro publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Cigro API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Cigro
provider_slug: cigro-io
schemes: []
scope_count: 10
scope_names:
- workspace:read
- sales:read
- ads:read
- margin:read
- orders:read
- settings:write
- catalog:write
- channels:write
- bi:write
- offline_access
scopes:
- description: Workspace overview, connected channels, collection status, analysis rules
  flows: []
  scope: workspace:read
- description: Sales, actual payment (결제금액), order counts, cancellation/return metrics
  flows: []
  scope: sales:read
- description: Ad spend, platform-reported conversions, ROAS, CPA
  flows: []
  scope: ads:read
- description: COGS (원가), contribution margin (공헌이익), net profit (순이익), SKU margin, cost rules & history
  flows: []
  scope: margin:read
- description: 'Order line details (excluding buyer PII: no buyer name, phone, or address)'
  flows: []
  scope: orders:read
- description: Estimated cost rate, shipping cost, channel commission, SKU/option COGS, extra costs, VAT/payment rules
  flows: []
  scope: settings:write
- description: Option-to-SKU mapping confirmation, SKU/brand grouping
  flows: []
  scope: catalog:write
- description: Generate channel integration start links and monitor sync progress (workspace owner only)
  flows: []
  scope: channels:write
- description: Create/update/delete BI datasets, custom tables, charts, and dashboards
  flows: []
  scope: bi:write
- description: Listed in authorization server scopes_supported (refresh tokens); not described in the docs.
  flows: []
  scope: offline_access
slug: cigro-io-scopes
source_filename: cigro-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://v2.cigro.io/.well-known/oauth-protected-resource/mcp\n- https://v2.cigro.io/.well-known/oauth-authorization-server\n- https://raw.githubusercontent.com/cigro-io/cigro-mcp/main/docs/llms-full.txt\ndocs: https://www.cigro.io/en/mcp\nscopes:\n- name: workspace:read\n  access: read\n  description: Workspace overview, connected channels, collection status, analysis rules\n- name: sales:read\n  access: read\n  description: Sales, actual payment (결제금액), order counts, cancellation/return metrics\n- name: ads:read\n  access: read\n  description: Ad spend, platform-reported conversions, ROAS, CPA\n- name: margin:read\n  access: read\n  description: COGS (원가), contribution margin (공헌이익), net profit (순이익), SKU margin, cost rules & history\n- name: orders:read\n  access: read\n  description: 'Order line details (excluding buyer PII: no buyer name, phone, or address)'\n- name: settings:write\n  access: write\n  description: Estimated\
  \ cost rate, shipping cost, channel commission, SKU/option COGS, extra costs, VAT/payment rules\n- name: catalog:write\n  access: write\n  description: Option-to-SKU mapping confirmation, SKU/brand grouping\n- name: channels:write\n  access: write\n  description: Generate channel integration start links and monitor sync progress (workspace owner only)\n- name: bi:write\n  access: write\n  description: Create/update/delete BI datasets, custom tables, charts, and dashboards\n- name: offline_access\n  access: token\n  description: Listed in authorization server scopes_supported (refresh tokens); not described in the docs.\n"
source_yaml_url: https://artifacts.apis.io/cigro-io/scopes/cigro-io-scopes.yml
summary_line: 10 scopes
tags:
- Company
- E-Commerce
- Analytics
- MCP
- South Korea
- Advertising
- Profitability
- Business Intelligence
token_bound: false
token_urls: []
---
