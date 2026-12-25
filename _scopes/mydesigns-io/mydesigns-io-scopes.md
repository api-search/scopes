---
authorization_urls: []
description: ''
docs: https://mydesigns.io/docs/integrations/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: MyDesigns Scopes
name_suffix: OAuth Scopes
note: No OpenAPI exists; the only scope signal is the protected-resource document (HTTP 200, 205 bytes).
oauth_evidence: true
overview: 'MyDesigns publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the MyDesigns API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MyDesigns
provider_slug: mydesigns-io
schemes: []
scope_count: 1
scope_names:
- offline_access
scopes:
- description: Listed in scopes_supported of the MCP server's OAuth protected resource metadata (RFC 9728). The docs publish no scope reference beyond it.
  flows: []
  scope: offline_access
slug: mydesigns-io-scopes
source_filename: mydesigns-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: MyDesigns OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://mcp.mydesigns.io/.well-known/oauth-protected-resource\ndocs: https://mydesigns.io/docs/integrations/mcp\nscopes:\n- name: offline_access\n  description: Listed in scopes_supported of the MCP server's OAuth protected resource metadata (RFC 9728). The docs publish no scope reference beyond it.\nnote: No OpenAPI exists; the only scope signal is the protected-resource document (HTTP 200, 205 bytes).\n"
source_yaml_url: https://artifacts.apis.io/mydesigns-io/scopes/mydesigns-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Print On Demand
- E-Commerce
- Digital Products
- Generative AI
- Mockups
- Etsy
- Shopify
- MCP
token_bound: false
token_urls: []
---
