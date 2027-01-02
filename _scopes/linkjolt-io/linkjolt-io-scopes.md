---
api_specs:
- filename: linkjolt-io-openapi-generated.yml
  format: yaml
  label: LinkJolt API
  slug: linkjolt-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkjolt-io/openapi/_ae-authored/linkjolt-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://www.linkjolt.io/developers/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: LinkJolt Scopes
name_suffix: OAuth Scopes
note: The REST API uses Bearer API keys with read / write / setup permissions plus a "Manage payouts" permission rather than OAuth scopes.
oauth_evidence: true
overview: 'LinkJolt publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the LinkJolt API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LinkJolt
provider_slug: linkjolt-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the LinkJolt MCP server (https://www.linkjolt.io/api/mcp); access is scoped to the merchant's active business and follows the plan the same way API keys do.
  flows: []
  scope: mcp
slug: linkjolt-io-scopes
source_filename: linkjolt-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.linkjolt.io/.well-known/oauth-authorization-server\ndocs: https://www.linkjolt.io/developers/mcp\nauthorization_server: https://www.linkjolt.io\nscopes:\n- name: mcp\n  description: Access to the LinkJolt MCP server (https://www.linkjolt.io/api/mcp); access is scoped to the merchant's active\n    business and follows the plan the same way API keys do.\n  surface: mcp\nnote: The REST API uses Bearer API keys with read / write / setup permissions plus a \"Manage payouts\" permission rather than\n  OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/linkjolt-io/scopes/linkjolt-io-scopes.yml
summary_line: 1 scope
tags:
- Affiliate Marketing
- Referral Programs
- Partner Programs
- Software-as-a-Service
- Payments
- Commissions
- MCP
- Webhook
token_bound: false
token_urls: []
---
