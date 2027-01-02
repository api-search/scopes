---
authorization_urls: []
description: ''
docs: https://www.auted.io/chatgpt-y-claude/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Auted Scopes
name_suffix: OAuth Scopes
note: The optional draft-invoice capability is enabled per connection inside Auted (Integraciones > ChatGPT y Claude), not via a separate advertised OAuth scope.
oauth_evidence: true
overview: 'Auted publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Auted API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Auted
provider_slug: auted-io
schemes: []
scope_count: 1
scope_names:
- auted.leer
scopes:
- description: Read access to the Auted data of the companies the user selects (invoices, expenses, receivables, VAT ledgers, modelo 303/210 calculations). The only scope advertised in scopes_supported.
  flows: []
  scope: auted.leer
slug: auted-io-scopes
source_filename: auted-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://panel.auted.io/.well-known/oauth-authorization-server\n- https://panel.auted.io/.well-known/oauth-protected-resource\ndocs: https://www.auted.io/chatgpt-y-claude/\nscopes:\n- name: auted.leer\n  description: Read access to the Auted data of the companies the user selects (invoices, expenses, receivables, VAT ledgers, modelo 303/210 calculations). The only scope advertised in scopes_supported.\n  resource: https://panel.auted.io/mcp\nnote: The optional draft-invoice capability is enabled per connection inside Auted (Integraciones > ChatGPT y Claude), not via a separate advertised OAuth scope.\n"
source_yaml_url: https://artifacts.apis.io/auted-io/scopes/auted-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Accounting
- Invoicing
- Tax
- Spain
- MCP
- Artificial Intelligence
- Small Business
token_bound: false
token_urls: []
---
