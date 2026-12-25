---
api_specs:
- filename: nteli-io-aftermarket-api-openapi.yml
  format: yaml
  label: Nteli Aftermarket API
  slug: nteli-io-aftermarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-aftermarket-api-openapi.yml
- filename: nteli-io-channel-api-openapi.yml
  format: yaml
  label: Nteli Channel API
  slug: nteli-io-channel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-channel-api-openapi.yml
- filename: nteli-io-configurations-api-openapi.yml
  format: yaml
  label: Nteli Configurations API
  slug: nteli-io-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-configurations-api-openapi.yml
- filename: nteli-io-deal-desk-api-openapi.yml
  format: yaml
  label: Nteli Deal Desk API
  slug: nteli-io-deal-desk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-deal-desk-api-openapi.yml
- filename: nteli-io-eco-api-openapi.yml
  format: yaml
  label: Nteli Eco API
  slug: nteli-io-eco-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-eco-api-openapi.yml
- filename: nteli-io-events-api-openapi.yml
  format: yaml
  label: Nteli Events API
  slug: nteli-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-events-api-openapi.yml
- filename: nteli-io-governance-api-openapi.yml
  format: yaml
  label: Nteli Governance API
  slug: nteli-io-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-governance-api-openapi.yml
- filename: nteli-io-insights-api-openapi.yml
  format: yaml
  label: Nteli Insights API
  slug: nteli-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-insights-api-openapi.yml
- filename: nteli-io-ledger-api-openapi.yml
  format: yaml
  label: Nteli Ledger API
  slug: nteli-io-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-ledger-api-openapi.yml
- filename: nteli-io-me-api-openapi.yml
  format: yaml
  label: Nteli Me API
  slug: nteli-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-me-api-openapi.yml
- filename: nteli-io-models-api-openapi.yml
  format: yaml
  label: Nteli Models API
  slug: nteli-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-models-api-openapi.yml
- filename: nteli-io-negotiations-api-openapi.yml
  format: yaml
  label: Nteli Negotiations API
  slug: nteli-io-negotiations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-negotiations-api-openapi.yml
- filename: nteli-io-order-packets-api-openapi.yml
  format: yaml
  label: Nteli Order Packets API
  slug: nteli-io-order-packets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-order-packets-api-openapi.yml
- filename: nteli-io-price-book-api-openapi.yml
  format: yaml
  label: Nteli Price Book API
  slug: nteli-io-price-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-price-book-api-openapi.yml
- filename: nteli-io-price-governance-add-on-api-openapi.yml
  format: yaml
  label: Nteli Price governance (add-on) API
  slug: nteli-io-price-governance-add-on-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-price-governance-add-on-api-openapi.yml
- filename: nteli-io-quotes-api-openapi.yml
  format: yaml
  label: Nteli Quotes API
  slug: nteli-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-quotes-api-openapi.yml
- filename: nteli-io-rebates-commissions-api-openapi.yml
  format: yaml
  label: Nteli Rebates Commissions API
  slug: nteli-io-rebates-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-rebates-commissions-api-openapi.yml
- filename: nteli-io-rule-watch-api-openapi.yml
  format: yaml
  label: Nteli Rule watch API
  slug: nteli-io-rule-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-rule-watch-api-openapi.yml
- filename: nteli-io-add-ons-api-openapi.yml
  format: yaml
  label: Nteli Add Ons API
  slug: nteli-io-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nteli-io/openapi/nteli-io-add-ons-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Nteli Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Nteli publishes 22 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nteli API on a user''s behalf.


  Tokens are issued from https://quote.nteli.io/api/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nteli
provider_slug: nteli-io
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://quote.nteli.io/api/v1/oauth/token
  name: clientCredentials
  source: openapi/nteli-io-openapi.yml
scope_count: 22
scope_names:
- aftermarket
- channel
- configure
- dealdesk
- eco:read
- eco:write
- events:read
- governance:read
- governance:write
- insights:read
- insights:write
- negotiate
- orders:create
- orders:read
- pricebook:propose
- pricebook:read
- quote:read
- quote:submit
- quote:won
- rebates
- rulewatch:propose
- rulewatch:read
scopes:
- description: Aftermarket add-on
  flows:
  - clientCredentials
  scope: aftermarket
- description: Channel add-on
  flows:
  - clientCredentials
  scope: channel
- description: Configure
  flows:
  - clientCredentials
  scope: configure
- description: Deal desk reviews, decisions and ledger
  flows:
  - clientCredentials
  scope: dealdesk
- description: 'ECO sync add-on: read'
  flows:
  - clientCredentials
  scope: eco:read
- description: 'ECO sync add-on: change'
  flows:
  - clientCredentials
  scope: eco:write
- description: Read events
  flows:
  - clientCredentials
  scope: events:read
- description: 'Governance: read'
  flows:
  - clientCredentials
  scope: governance:read
- description: 'Governance: change'
  flows:
  - clientCredentials
  scope: governance:write
- description: Read revenue intelligence
  flows:
  - clientCredentials
  scope: insights:read
- description: Load deal history
  flows:
  - clientCredentials
  scope: insights:write
- description: Agent-to-agent quoting and negotiation
  flows:
  - clientCredentials
  scope: negotiate
- description: Make and complete order packets
  flows:
  - clientCredentials
  scope: orders:create
- description: Read order packets
  flows:
  - clientCredentials
  scope: orders:read
- description: Propose price changes
  flows:
  - clientCredentials
  scope: pricebook:propose
- description: Read your prices
  flows:
  - clientCredentials
  scope: pricebook:read
- description: Read quotes
  flows:
  - clientCredentials
  scope: quote:read
- description: Submit quotes
  flows:
  - clientCredentials
  scope: quote:submit
- description: Mark quotes won
  flows:
  - clientCredentials
  scope: quote:won
- description: Rebates & commissions
  flows:
  - clientCredentials
  scope: rebates
- description: Work rule watch hits
  flows:
  - clientCredentials
  scope: rulewatch:propose
- description: Read rule watch
  flows:
  - clientCredentials
  scope: rulewatch:read
slug: nteli-io-scopes
source_filename: nteli-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/nteli-io-openapi.yml\nschemes:\n- name: clientCredentials\n  source: openapi/nteli-io-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://quote.nteli.io/api/v1/oauth/token\nscopes:\n- scope: aftermarket\n  description: Aftermarket add-on\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: channel\n  description: Channel add-on\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: configure\n  description: Configure\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: dealdesk\n  description: Deal desk reviews, decisions and ledger\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: eco:read\n  description: 'ECO sync add-on: read'\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: eco:write\n  description: 'ECO sync\
  \ add-on: change'\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: events:read\n  description: Read events\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: governance:read\n  description: 'Governance: read'\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: governance:write\n  description: 'Governance: change'\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: insights:read\n  description: Read revenue intelligence\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: insights:write\n  description: Load deal history\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: negotiate\n  description: Agent-to-agent quoting and negotiation\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: orders:create\n  description: Make and complete\
  \ order packets\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: orders:read\n  description: Read order packets\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: pricebook:propose\n  description: Propose price changes\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: pricebook:read\n  description: Read your prices\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: quote:read\n  description: Read quotes\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: quote:submit\n  description: Submit quotes\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: quote:won\n  description: Mark quotes won\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: rebates\n  description: Rebates & commissions\n  flows:\n  - clientCredentials\n  sources:\n\
  \  - openapi/nteli-io-openapi.yml\n- scope: rulewatch:propose\n  description: Work rule watch hits\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n- scope: rulewatch:read\n  description: Read rule watch\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/nteli-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/nteli-io/scopes/nteli-io-scopes.yml
summary_line: 22 scopes · clientCredentials
tags:
- Company
- CPQ
- Quoting
- Manufacturing
- Quote-to-Cash
- Salesforce
- MCP
- Pricing
- Channel Revenue Management
token_bound: false
token_urls:
- https://quote.nteli.io/api/v1/oauth/token
---
