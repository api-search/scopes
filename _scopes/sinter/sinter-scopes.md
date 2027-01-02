---
api_specs:
- filename: sinter-customer-api-openapi.yml
  format: yaml
  label: Sinter Customer API
  slug: sinter-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinter/openapi/sinter-customer-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.sinter.systems/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Sinter Scopes
name_suffix: OAuth Scopes
note: The same three scopes govern API keys, device logins and OAuth connections to the MCP server. New keys and device logins get quotes and orders; purchase only when asked for and allowed by the account owner (Allow purchases). The OAuth protected-resource metadata advertises scopes_supported [quotes, orders].
oauth_evidence: true
overview: 'Sinter publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sinter API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sinter
provider_slug: sinter
schemes: []
scope_count: 3
scope_names:
- quotes
- orders
- purchase
scopes:
- description: Upload models; read, requote, claim and withdraw quotes; price delivery.
  flows: []
  scope: quotes
- description: Read and cancel orders.
  flows: []
  scope: orders
- description: Accept quotes and open their checkout. Only when the account owner turns on Allow purchases for the key or agent.
  flows: []
  scope: purchase
slug: sinter-scopes
source_filename: sinter-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.sinter.systems/docs/authentication\ndocs: https://www.sinter.systems/docs/authentication\nname: Sinter OAuth and API key scopes\nnote: The same three scopes govern API keys, device logins and OAuth connections to the MCP server. New keys and device logins get quotes and orders; purchase only when asked for and allowed by the account\n  owner (Allow purchases). The OAuth protected-resource metadata advertises scopes_supported [quotes, orders].\nscopes:\n- name: quotes\n  description: Upload models; read, requote, claim and withdraw quotes; price delivery.\n  default: true\n- name: orders\n  description: Read and cancel orders.\n  default: true\n- name: purchase\n  description: Accept quotes and open their checkout. Only when the account owner turns on Allow purchases for the key or agent.\n  default: false\n  sensitive: true\n"
source_yaml_url: https://artifacts.apis.io/sinter/scopes/sinter-scopes.yml
summary_line: 3 scopes
tags:
- Company
- 3D Printing
- Manufacturing
- Quoting
- Order
- MCP
- AI Agents
token_bound: false
token_urls: []
---
