---
api_specs:
- filename: surebright-order-api-openapi.yml
  format: yaml
  label: SureBright Order API
  slug: surebright-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-order-api-openapi.yml
- filename: surebright-orders-api-openapi.yml
  format: yaml
  label: SureBright Orders API
  slug: surebright-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-orders-api-openapi.yml
- filename: surebright-quotes-api-openapi.yml
  format: yaml
  label: SureBright Quotes API
  slug: surebright-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-quotes-api-openapi.yml
- filename: surebright-storecategory-api-openapi.yml
  format: yaml
  label: SureBright Store Category API
  slug: surebright-storecategory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surebright/openapi/surebright-storecategory-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.surebright.com/ai-agents/merchant-connector.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: SureBright Scopes
name_suffix: OAuth Scopes
note: store.* scopes from the MCP protected-resource metadata; descriptions from the connector docs mapping of the consent page choices.
oauth_evidence: true
overview: 'SureBright publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the SureBright API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SureBright
provider_slug: surebright
schemes: []
scope_count: 3
scope_names:
- store.read
- store.write
- sales.write
scopes:
- description: Look things up. It is never offered a way to change anything (MCP connector "read your store").
  flows: []
  scope: store.read
- description: Look things up and make changes, each one only after you confirm it (MCP connector "read and change your store").
  flows: []
  scope: store.write
- description: Merchant grant a SureBright Connect partner needs to create whole-system contracts on the merchant's behalf.
  flows: []
  scope: sales.write
slug: surebright-scopes
source_filename: surebright-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: SureBright OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://mcp.surebright.com/.well-known/oauth-protected-resource/store-admin\ndocs: https://docs.surebright.com/ai-agents/merchant-connector.md\nscopes:\n- name: store.read\n  description: Look things up. It is never offered a way to change anything (MCP connector \"read your store\").\n  surface: mcp\n- name: store.write\n  description: Look things up and make changes, each one only after you confirm it (MCP connector \"read and change your store\").\n  surface: mcp\n- name: sales.write\n  description: Merchant grant a SureBright Connect partner needs to create whole-system contracts on the merchant's behalf.\n  surface: partner-sign-in\n  source: https://docs.surebright.com/api-reference/endpoint/order/request-conventions.md\nnote: store.* scopes from the MCP protected-resource metadata; descriptions from the connector docs mapping of the consent page choices.\n"
source_yaml_url: https://artifacts.apis.io/surebright/scopes/surebright-scopes.yml
summary_line: 3 scopes
tags:
- Warranty
- Product Protection
- Extended Warranty
- Shipping Protection
- E-Commerce
- Point-of-Sale
- Insurance
- MCP
token_bound: false
token_urls: []
---
