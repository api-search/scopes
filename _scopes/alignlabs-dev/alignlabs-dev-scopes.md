---
api_specs:
- filename: alignlabs-dev-accounts-api-api-openapi.yml
  format: yaml
  label: Align Accounts API
  slug: alignlabs-dev-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-accounts-api-api-openapi.yml
- filename: alignlabs-dev-cross-chain-transfers-api-api-openapi.yml
  format: yaml
  label: Align Cross Chain Transfers API
  slug: alignlabs-dev-cross-chain-transfers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-cross-chain-transfers-api-api-openapi.yml
- filename: alignlabs-dev-customers-api-api-openapi.yml
  format: yaml
  label: Align Customers API
  slug: alignlabs-dev-customers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-customers-api-api-openapi.yml
- filename: alignlabs-dev-developer-api-api-openapi.yml
  format: yaml
  label: Align Developer API
  slug: alignlabs-dev-developer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-developer-api-api-openapi.yml
- filename: alignlabs-dev-eligibility-api-openapi.yml
  format: yaml
  label: Align Eligibility API
  slug: alignlabs-dev-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-eligibility-api-openapi.yml
- filename: alignlabs-dev-external-accounts-api-api-openapi.yml
  format: yaml
  label: Align External Accounts API
  slug: alignlabs-dev-external-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-external-accounts-api-api-openapi.yml
- filename: alignlabs-dev-files-api-api-openapi.yml
  format: yaml
  label: Align Files API
  slug: alignlabs-dev-files-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-files-api-api-openapi.yml
- filename: alignlabs-dev-offramp-api-api-openapi.yml
  format: yaml
  label: Align Offramp API
  slug: alignlabs-dev-offramp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-offramp-api-api-openapi.yml
- filename: alignlabs-dev-onramp-api-api-openapi.yml
  format: yaml
  label: Align Onramp API
  slug: alignlabs-dev-onramp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-onramp-api-api-openapi.yml
- filename: alignlabs-dev-stablecoin-cost-index-api-openapi.yml
  format: yaml
  label: Align Stablecoin Cost Index API
  slug: alignlabs-dev-stablecoin-cost-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-stablecoin-cost-index-api-openapi.yml
- filename: alignlabs-dev-stablecoin-fees-api-openapi.yml
  format: yaml
  label: Align Stablecoin Fees API
  slug: alignlabs-dev-stablecoin-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-stablecoin-fees-api-openapi.yml
- filename: alignlabs-dev-virtual-accounts-api-api-openapi.yml
  format: yaml
  label: Align Virtual Accounts API
  slug: alignlabs-dev-virtual-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-virtual-accounts-api-api-openapi.yml
authorization_urls: []
description: ''
docs: https://alignlabs.dev/mcp/account
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Align Scopes
name_suffix: OAuth Scopes
note: Descriptions paraphrase the capabilities stated on https://alignlabs.dev/mcp/account; scope names are verbatim from the protected-resource document.
oauth_evidence: true
overview: 'Align publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Align API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Align
provider_slug: alignlabs-dev
schemes: []
scope_count: 3
scope_names:
- account:read
- invoices:write
- bills:write
scopes:
- description: 'Read one verified Align account: balances, transactions, invoices, bills, masked recipients, account details for payers.'
  flows: []
  scope: account:read
- description: Draft an invoice for the person to check, issue and send in Align (requires member or admin role).
  flows: []
  scope: invoices:write
- description: Add a supplier bill marked Needs review (requires member or admin role).
  flows: []
  scope: bills:write
slug: alignlabs-dev-scopes
source_filename: alignlabs-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://pay.alignlabs.dev/.well-known/oauth-protected-resource (HTTP 200)\ndocs: https://alignlabs.dev/mcp/account\nresource: https://pay.alignlabs.dev/api/mcp\nauthorization_servers:\n- https://pay.alignlabs.dev\nscopes:\n- name: account:read\n  description: 'Read one verified Align account: balances, transactions, invoices, bills, masked recipients, account details for payers.'\n- name: invoices:write\n  description: Draft an invoice for the person to check, issue and send in Align (requires member or admin role).\n- name: bills:write\n  description: Add a supplier bill marked Needs review (requires member or admin role).\nnote: Descriptions paraphrase the capabilities stated on https://alignlabs.dev/mcp/account; scope names are verbatim from the protected-resource document.\n"
source_yaml_url: https://artifacts.apis.io/alignlabs-dev/scopes/alignlabs-dev-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Payments
- Stablecoins
- Cross-Border Payments
- Virtual Accounts
- On-Ramp
- Off-Ramp
- Fintech
- MCP
token_bound: false
token_urls: []
---
