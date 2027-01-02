---
api_specs:
- filename: allscale-io-openapi-generated.yml
  format: yaml
  label: AllScale Open API
  slug: allscale-open-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allscale-io/openapi/_ae-authored/allscale-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://github.com/allscale-io/allscale-mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AllScale Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AllScale publishes 13 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AllScale API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AllScale
provider_slug: allscale-io
schemes: []
scope_count: 13
scope_names:
- account:read
- wallet:read
- transaction:read
- invoice:read
- claim_link:read
- va:read
- card:read
- contact:read
- invoice:write
- checkout:write
- payment:prepare
- claim_link:prepare
- claim_link:auto_payout
scopes:
- description: ''
  flows: []
  scope: account:read
- description: ''
  flows: []
  scope: wallet:read
- description: ''
  flows: []
  scope: transaction:read
- description: ''
  flows: []
  scope: invoice:read
- description: ''
  flows: []
  scope: claim_link:read
- description: ''
  flows: []
  scope: va:read
- description: ''
  flows: []
  scope: card:read
- description: ''
  flows: []
  scope: contact:read
- description: ''
  flows: []
  scope: invoice:write
- description: ''
  flows: []
  scope: checkout:write
- description: ''
  flows: []
  scope: payment:prepare
- description: ''
  flows: []
  scope: claim_link:prepare
- description: Required for create and cancel auto-payout; the * wildcard scope does not grant it.
  flows: []
  scope: claim_link:auto_payout
slug: allscale-io-scopes
source_filename: allscale-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: AllScale OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://mcp.allscale.io/.well-known/oauth-protected-resource\ndocs: https://github.com/allscale-io/allscale-mcp\napplies_to: AllScale MCP Server (OAuth). The Open API uses HMAC store credentials with store-level scopes such as claim_link:auto_payout (https://developer.allscale.io/api-reference/claim-links/create-auto-payout); the CLI uses <category>:<tier> scopes such as invoice:read_only (https://docs.allscale.io/allscale-cli/command-line-interface).\nscopes:\n- name: account:read\n- name: wallet:read\n- name: transaction:read\n- name: invoice:read\n- name: claim_link:read\n- name: va:read\n- name: card:read\n- name: contact:read\n- name: invoice:write\n- name: checkout:write\n- name: payment:prepare\n- name: claim_link:prepare\n- name: claim_link:auto_payout\n  surface: Open API store scope\n  description: Required for create and cancel auto-payout; the * wildcard scope does not grant it.\n  source:\
  \ https://developer.allscale.io/api-reference/claim-links/cancel-auto-payout\n"
source_yaml_url: https://artifacts.apis.io/allscale-io/scopes/allscale-io-scopes.yml
summary_line: 13 scopes
tags:
- Company
- Payments
- Stablecoins
- Cryptocurrency
- Checkout
- Payouts
- Invoicing
- Fintech
- MCP
token_bound: false
token_urls: []
---
