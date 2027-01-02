---
api_specs:
- filename: billybot-ai-authentication-api-openapi.yml
  format: yaml
  label: BillyBot Authentication API
  slug: billybot-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billybot-ai/openapi/billybot-ai-authentication-api-openapi.yml
- filename: billybot-ai-cutting-plans-api-openapi.yml
  format: yaml
  label: BillyBot Cutting plans API
  slug: billybot-ai-cutting-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billybot-ai/openapi/billybot-ai-cutting-plans-api-openapi.yml
- filename: billybot-ai-editor-api-openapi.yml
  format: yaml
  label: BillyBot Editor API
  slug: billybot-ai-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billybot-ai/openapi/billybot-ai-editor-api-openapi.yml
authorization_urls: []
description: ''
docs: https://billybot.ai/ai-assistants/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: BillyBot Scopes
name_suffix: OAuth Scopes
note: Scope names from the protected-resource and authorization-server metadata; descriptions paraphrase the permission labels on the ai-assistants page, mapped by matching label to scope name (the page does not print the scope strings beside each label, except flooring:tools and offline_access named in llms.txt).
oauth_evidence: true
overview: 'BillyBot publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BillyBot API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BillyBot
provider_slug: billybot-ai
schemes: []
scope_count: 7
scope_names:
- business:read
- billy:work
- finance:read
- content:read
- flooring:tools
- flooring:products
- offline_access
scopes:
- description: 'Look up business records: customers, products, jobs, saved drawings and work bookings, including site addresses and crew assignments.'
  flows: []
  scope: business:read
- description: 'Ask Billy to do work: send requests and follow-ups in your own words; supported changes may wait for owner approval via a review link.'
  flows: []
  scope: billy:work
- description: 'Prices and finances: buying and selling prices, quotes, invoices, balances and reports.'
  flows: []
  scope: finance:read
- description: 'Messages and document contents: business correspondence and shareable documents.'
  flows: []
  scope: content:read
- description: 'Use flooring tools: quantities, cuts, totals and manufacturer guides; on its own shares nothing from the business.'
  flows: []
  scope: flooring:tools
- description: 'Include my products (office plan): product list, sell rates, pack sizes and confirmed product documents.'
  flows: []
  scope: flooring:products
- description: 'Stay connected: keeps a connection for up to 90 days.'
  flows: []
  scope: offline_access
slug: billybot-ai-scopes
source_filename: billybot-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.billybot.ai/.well-known/oauth-protected-resource\n- https://billybot.ai/ai-assistants/\ndocs: https://billybot.ai/ai-assistants/\napplies_to: https://app.billybot.ai/api/mcp\nnote: Scope names from the protected-resource and authorization-server metadata; descriptions paraphrase the permission labels on the ai-assistants page, mapped by matching label to scope name (the page does not print the scope strings beside each label, except flooring:tools and offline_access named in llms.txt).\nscopes:\n- name: business:read\n  description: 'Look up business records: customers, products, jobs, saved drawings and work bookings, including site addresses and crew assignments.'\n- name: billy:work\n  description: 'Ask Billy to do work: send requests and follow-ups in your own words; supported changes may wait for owner approval via a review link.'\n- name: finance:read\n  description: 'Prices and finances: buying and selling\
  \ prices, quotes, invoices, balances and reports.'\n- name: content:read\n  description: 'Messages and document contents: business correspondence and shareable documents.'\n- name: flooring:tools\n  description: 'Use flooring tools: quantities, cuts, totals and manufacturer guides; on its own shares nothing from the business.'\n- name: flooring:products\n  description: 'Include my products (office plan): product list, sell rates, pack sizes and confirmed product documents.'\n- name: offline_access\n  description: 'Stay connected: keeps a connection for up to 90 days.'\n"
source_yaml_url: https://artifacts.apis.io/billybot-ai/scopes/billybot-ai-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Flooring
- Construction
- Quoting
- Estimating
- Invoicing
- Artificial Intelligence
- MCP
- Small Business
- United Kingdom
token_bound: false
token_urls: []
---
