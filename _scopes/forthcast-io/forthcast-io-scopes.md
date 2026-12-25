---
authorization_urls: []
description: ''
docs: https://www.forthcast.io/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Forthcast Scopes
name_suffix: OAuth Scopes
note: scopes_supported is identical in the protected-resource metadata and in https://app.forthcast.io/.well-known/oauth-authorization-server. The apis.yml description also states the store tools sit behind scope inventory:read.
oauth_evidence: true
overview: 'Forthcast publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Forthcast API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Forthcast
provider_slug: forthcast-io
schemes: []
scope_count: 1
scope_names:
- inventory:read
scopes:
- description: Read-only access to live Shopify store inventory planning data through the Forthcast MCP connector (llms.txt - "6 read-only live Shopify store tools via OAuth. Stock, settings, and purchase orders still change only inside Forthcast.")
  flows: []
  scope: inventory:read
slug: forthcast-io-scopes
source_filename: forthcast-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.forthcast.io/.well-known/oauth-protected-resource\ndocs: https://www.forthcast.io/llms.txt\nname: Forthcast OAuth scopes\nnote: scopes_supported is identical in the protected-resource metadata and in\n  https://app.forthcast.io/.well-known/oauth-authorization-server. The apis.yml description also states the\n  store tools sit behind scope inventory:read.\nscopes:\n- name: inventory:read\n  description: Read-only access to live Shopify store inventory planning data through the Forthcast MCP connector\n    (llms.txt - \"6 read-only live Shopify store tools via OAuth. Stock, settings, and purchase orders still change only inside Forthcast.\")\n  applies_to: https://app.forthcast.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/forthcast-io/scopes/forthcast-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Inventory Management
- Demand Forecasting
- Shopify
- E-Commerce
- Purchase Orders
- Model Context Protocol
token_bound: false
token_urls: []
---
