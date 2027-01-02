---
api_specs:
- filename: shopblips-com-openapi-generated.yml
  format: yaml
  label: Shopblips API
  slug: shopblips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopblips-com/openapi/_ae-authored/shopblips-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://shopblips.com/docs/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Shopblips Scopes
name_suffix: OAuth Scopes
note: The docs name only "the read scope from Shopblips OAuth metadata". The full list is read from the live protected-resource metadata. The docs do not describe checkout, export or write, so they carry no description here.
oauth_evidence: true
overview: 'Shopblips publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Shopblips API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Shopblips
provider_slug: shopblips-com
schemes: []
scope_count: 7
scope_names:
- https://api.shopblips.com/read
- https://api.shopblips.com/write
- https://api.shopblips.com/export
- https://api.shopblips.com/checkout
- https://api.shopblips.com/v1/24-hour-list/account/mcp/read
- openid
- email
scopes:
- description: Read scope the docs tell REST clients to use ("Use the read scope from Shopblips OAuth metadata"). A 403 "Missing permission" means check this scope and reconnect.
  flows: []
  scope: https://api.shopblips.com/read
- description: ''
  flows: []
  scope: https://api.shopblips.com/write
- description: ''
  flows: []
  scope: https://api.shopblips.com/export
- description: ''
  flows: []
  scope: https://api.shopblips.com/checkout
- description: Scope requested by the hosted MCP endpoint in its WWW-Authenticate challenge, alongside openid and email.
  flows: []
  scope: https://api.shopblips.com/v1/24-hour-list/account/mcp/read
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: email
slug: shopblips-com-scopes
source_filename: shopblips-com-scopes.yml
source_heading: OAuth Scopes
source_url: https://shopblips.com/docs/mcp/
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://shopblips.com/docs/mcp/\ndocs: https://shopblips.com/docs/mcp/\nsources:\n- https://shopblips.com/docs/mcp/\n- https://api.shopblips.com/.well-known/oauth-protected-resource\nnote: The docs name only \"the read scope from Shopblips OAuth metadata\". The full list is read from the live protected-resource metadata. The docs do not describe checkout, export or write, so they carry no description here.\nscopes:\n- name: https://api.shopblips.com/read\n  description: Read scope the docs tell REST clients to use (\"Use the read scope from Shopblips OAuth metadata\"). A 403 \"Missing permission\" means check this scope and reconnect.\n  source: https://api.shopblips.com/.well-known/oauth-protected-resource\n  documented: true\n- name: https://api.shopblips.com/write\n  source: https://api.shopblips.com/.well-known/oauth-protected-resource\n  documented: false\n- name: https://api.shopblips.com/export\n  source: https://api.shopblips.com/.well-known/oauth-protected-resource\n\
  \  documented: false\n- name: https://api.shopblips.com/checkout\n  source: https://api.shopblips.com/.well-known/oauth-protected-resource\n  documented: false\n- name: https://api.shopblips.com/v1/24-hour-list/account/mcp/read\n  description: Scope requested by the hosted MCP endpoint in its WWW-Authenticate challenge, alongside openid and email.\n  source: https://api.shopblips.com/v1/24-hour-list/account/oauth-protected-resource\n  documented: false\n- name: openid\n  source: https://api.shopblips.com/v1/24-hour-list/account/oauth-protected-resource\n- name: email\n  source: https://api.shopblips.com/v1/24-hour-list/account/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/shopblips-com/scopes/shopblips-com-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Shopify
- E-Commerce
- Lead Generation
- Sales Intelligence
- MCP
- OAuth
token_bound: false
token_urls: []
---
