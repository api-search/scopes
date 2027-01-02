---
api_specs:
- filename: overview
  format: yaml
  label: Notabene Node API (v2.1)
  slug: notabene-node-api-v21
  spec_type: Postman
  url: https://www.postman.com/notabene/notabene-public-travel-rule-apis/overview
- filename: notabene-address-ownership-api-openapi.yml
  format: yaml
  label: Notabene Address Ownership API
  slug: notabene-address-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-address-ownership-api-openapi.yml
- filename: notabene-audit-log-api-openapi.yml
  format: yaml
  label: Notabene Audit Log API
  slug: notabene-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-audit-log-api-openapi.yml
- filename: notabene-baselinesecurity-api-openapi.yml
  format: yaml
  label: Notabene Baseline Security API
  slug: notabene-baselinesecurity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-baselinesecurity-api-openapi.yml
- filename: notabene-entities-api-openapi.yml
  format: yaml
  label: Notabene Entities API
  slug: notabene-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-entities-api-openapi.yml
- filename: notabene-entity-api-openapi.yml
  format: yaml
  label: Notabene Entity API
  slug: notabene-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-entity-api-openapi.yml
- filename: notabene-members-api-openapi.yml
  format: yaml
  label: Notabene Members API
  slug: notabene-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-members-api-openapi.yml
- filename: notabene-network-api-openapi.yml
  format: yaml
  label: Notabene Network API
  slug: notabene-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-network-api-openapi.yml
- filename: notabene-pii-api-openapi.yml
  format: yaml
  label: Notabene PII API
  slug: notabene-pii-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-pii-api-openapi.yml
- filename: notabene-relationships-api-openapi.yml
  format: yaml
  label: Notabene Relationships API
  slug: notabene-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-relationships-api-openapi.yml
- filename: notabene-transfer-checks-api-openapi.yml
  format: yaml
  label: Notabene Transfer Checks API
  slug: notabene-transfer-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfer-checks-api-openapi.yml
- filename: notabene-transfer-operations-api-openapi.yml
  format: yaml
  label: Notabene Transfer Operations API
  slug: notabene-transfer-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfer-operations-api-openapi.yml
- filename: notabene-transfers-api-openapi.yml
  format: yaml
  label: Notabene Transfers API
  slug: notabene-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notabene/openapi/notabene-transfers-api-openapi.yml
authorization_urls: []
description: Each API call lists the permission its token must carry; a request from a token without that permission answers 403 `missing required scopes`. Scopes below were collected from the v2.1 API reference index (llms.txt). Delegate tokens default to read:transfer, read:vasp, read:walletproof and create:address.
docs: https://devx.notabene.id/v2.1/reference
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Notabene Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Notabene publishes 22 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Notabene API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Notabene
provider_slug: notabene
schemes: []
scope_count: 22
scope_names:
- read:transfer
- read:vasp
- read:walletproof
- read:address
- read:policy
- read:kybrequest
- read:organization-member
- create:address
- create:delegatetoken
- create:kybrequest
- update:vasp
- update:agent
- update:policy
- update:walletproof
- update:kybrequest
- authorize:transfer
- settle:transfer
- reject:transfer
- delete:address
- delete:customer
- delete:policy
- revoke:kybrequest
scopes:
- description: Read transfers (list, get, search, match). Default on delegate tokens.
  flows: []
  scope: read:transfer
- description: Read VASP/registry data (assets, chains, currencies, entities, jurisdictions, network). Default on delegate tokens.
  flows: []
  scope: read:vasp
- description: Read wallet ownership proofs. Default on delegate tokens.
  flows: []
  scope: read:walletproof
- description: Read registered wallet addresses.
  flows: []
  scope: read:address
- description: Read policy and rule configuration.
  flows: []
  scope: read:policy
- description: Read KYB access requests received or raised.
  flows: []
  scope: read:kybrequest
- description: Read organization members and roles.
  flows: []
  scope: read:organization-member
- description: Register wallet addresses. Default on delegate tokens.
  flows: []
  scope: create:address
- description: Mint delegate tokens for one of the institution's customers.
  flows: []
  scope: create:delegatetoken
- description: Raise a KYB access request to a counterparty.
  flows: []
  scope: create:kybrequest
- description: Update the institution's VASP registry (assets, chains, currencies, trust settings, jurisdictions).
  flows: []
  scope: update:vasp
- description: Update agent/institution records.
  flows: []
  scope: update:agent
- description: Create or modify authorization policies and rules.
  flows: []
  scope: update:policy
- description: Submit or alter wallet ownership proofs.
  flows: []
  scope: update:walletproof
- description: Approve, decline or respond to a KYB access request.
  flows: []
  scope: update:kybrequest
- description: Authorize transfers, approve flagged transfers (force-authorize), resolve or reject requirements on a transfer.
  flows: []
  scope: authorize:transfer
- description: Record on-chain settlement of an authorized transfer or payment.
  flows: []
  scope: settle:transfer
- description: Reject or cancel a transfer or payment.
  flows: []
  scope: reject:transfer
- description: Delete a registered wallet address.
  flows: []
  scope: delete:address
- description: Delete a customer record (only if not referenced by transfers).
  flows: []
  scope: delete:customer
- description: Delete a policy.
  flows: []
  scope: delete:policy
- description: Revoke a KYB access request.
  flows: []
  scope: revoke:kybrequest
slug: notabene-scopes
source_filename: notabene-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://devx.notabene.id/v2.1/docs/auth-v21\ndocs: https://devx.notabene.id/v2.1/reference\nname: Notabene OAuth scopes (permissions)\ndescription: Each API call lists the permission its token must carry; a request\n  from a token without that permission answers 403 `missing required scopes`.\n  Scopes below were collected from the v2.1 API reference index (llms.txt). Delegate\n  tokens default to read:transfer, read:vasp, read:walletproof and create:address.\nscopes:\n- name: read:transfer\n  description: Read transfers (list, get, search, match). Default on delegate tokens.\n- name: read:vasp\n  description: Read VASP/registry data (assets, chains, currencies, entities,\n    jurisdictions, network). Default on delegate tokens.\n- name: read:walletproof\n  description: Read wallet ownership proofs. Default on delegate tokens.\n- name: read:address\n  description: Read registered wallet addresses.\n- name: read:policy\n  description:\
  \ Read policy and rule configuration.\n- name: read:kybrequest\n  description: Read KYB access requests received or raised.\n- name: read:organization-member\n  description: Read organization members and roles.\n- name: create:address\n  description: Register wallet addresses. Default on delegate tokens.\n- name: create:delegatetoken\n  description: Mint delegate tokens for one of the institution's customers.\n- name: create:kybrequest\n  description: Raise a KYB access request to a counterparty.\n- name: update:vasp\n  description: Update the institution's VASP registry (assets, chains, currencies,\n    trust settings, jurisdictions).\n- name: update:agent\n  description: Update agent/institution records.\n- name: update:policy\n  description: Create or modify authorization policies and rules.\n- name: update:walletproof\n  description: Submit or alter wallet ownership proofs.\n- name: update:kybrequest\n  description: Approve, decline or respond to a KYB access request.\n- name: authorize:transfer\n\
  \  description: Authorize transfers, approve flagged transfers (force-authorize),\n    resolve or reject requirements on a transfer.\n- name: settle:transfer\n  description: Record on-chain settlement of an authorized transfer or payment.\n- name: reject:transfer\n  description: Reject or cancel a transfer or payment.\n- name: delete:address\n  description: Delete a registered wallet address.\n- name: delete:customer\n  description: Delete a customer record (only if not referenced by transfers).\n- name: delete:policy\n  description: Delete a policy.\n- name: revoke:kybrequest\n  description: Revoke a KYB access request.\n"
source_yaml_url: https://artifacts.apis.io/notabene/scopes/notabene-scopes.yml
summary_line: 22 scopes
tags:
- Company
- Crypto Compliance
- Travel Rule
- Stablecoin Payments
- Transaction Authorization
- Digital Assets
- Blockchain
- Regulations
token_bound: false
token_urls: []
---
