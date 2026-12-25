---
authorization_urls: []
description: ''
docs: https://docs.formule.io/developers/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Formule Scopes
name_suffix: OAuth Scopes
note: 'No OpenAPI exists, so nothing was derived. The MCP docs name a single OAuth scope and state that scopes are not permissions: "Scopes are not permissions. Do not design around them. Design around roles." Write access depends on the user''s role (agent, branch manager, ...) and on per-tool read-only annotations.'
oauth_evidence: true
overview: 'Formule publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Formule API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Formule
provider_slug: formule-io
schemes: []
scope_count: 1
scope_names:
- email
scopes:
- description: The only scope requested by the Formule MCP OAuth 2.1 flow. It does not gate read or write; there is no read-only token.
  flows: []
  scope: email
slug: formule-io-scopes
source_filename: formule-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.formule.io/developers/mcp/\ndocs: https://docs.formule.io/developers/mcp/\nnote: >-\n  No OpenAPI exists, so nothing was derived. The MCP docs name a single OAuth scope and state that scopes are not\n  permissions: \"Scopes are not permissions. Do not design around them. Design around roles.\" Write access depends\n  on the user's role (agent, branch manager, ...) and on per-tool read-only annotations.\nscopes:\n- name: email\n  description: The only scope requested by the Formule MCP OAuth 2.1 flow. It does not gate read or write; there is no read-only token.\n"
source_yaml_url: https://artifacts.apis.io/formule-io/scopes/formule-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Real Estate
- CRM
- Artificial Intelligence
- Lead Management
- WhatsApp
- MCP
- PropTech
token_bound: false
token_urls: []
---
