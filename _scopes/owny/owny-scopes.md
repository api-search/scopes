---
api_specs:
- filename: owny-openapi-generated.yml
  format: yaml
  label: OWNY External API
  slug: owny-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/owny/openapi/_ae-authored/owny-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://developers.owny.com/concepts/authorization/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: OWNY Scopes
name_suffix: OAuth Scopes
note: A client created without an explicit scope list is granted the four base scopes; the others are opt-in. A key’s scopes are fixed when it is created — to add a scope, create a new key. A token missing a required scope returns 403.
oauth_evidence: true
overview: 'OWNY publishes 14 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the OWNY API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: OWNY
provider_slug: owny
schemes: []
scope_count: 14
scope_names:
- accounts:list
- balances:read
- transactions:list
- payments
- clients:read
- clients:write
- beneficiaries:read
- beneficiaries:write
- webhooks:manage
- screening:read
- screening:write
- screenings:read
- screenings:write
- compliance:read
scopes:
- description: List and read accounts
  flows: []
  scope: accounts:list
- description: Read wallet balances
  flows: []
  scope: balances:read
- description: Read transaction history
  flows: []
  scope: transactions:list
- description: Initiate and manage wire payments (incl. ISO 20022 pacs.008 / pacs.009)
  flows: []
  scope: payments
- description: List and read clients (C2)
  flows: []
  scope: clients:read
- description: Create, update, and disable clients
  flows: []
  scope: clients:write
- description: List and read beneficiaries
  flows: []
  scope: beneficiaries:read
- description: Register, update, and delete beneficiaries
  flows: []
  scope: beneficiaries:write
- description: Register and manage webhooks
  flows: []
  scope: webhooks:manage
- description: Read the screening cases that hold your payments, their findings and RFI
  flows: []
  scope: screening:read
- description: Answer a case RFI, upload its documents, clear findings and close the case
  flows: []
  scope: screening:write
- description: 'Read the on-demand screenings of Compliance → Screenings: list, report, PDF, credit'
  flows: []
  scope: screenings:read
- description: Start, stop and delete screenings and upload their documents (each start uses a credit)
  flows: []
  scope: screenings:write
- description: Read the compliance requests Owny sends you, their files, and the informationRequest of a wire
  flows: []
  scope: compliance:read
slug: owny-scopes
source_filename: owny-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://developers.owny.com/concepts/authorization/\ndocs: https://developers.owny.com/concepts/authorization/\nname: OWNY External API scopes\nnote: A client created without an explicit scope list is granted the four base scopes; the others are opt-in. A key’s scopes are fixed when it is created — to add a scope, create a new key. A token missing\n  a required scope returns 403.\nscopes:\n- name: accounts:list\n  description: List and read accounts\n  default: true\n- name: balances:read\n  description: Read wallet balances\n  default: true\n- name: transactions:list\n  description: Read transaction history\n  default: true\n- name: payments\n  description: Initiate and manage wire payments (incl. ISO 20022 pacs.008 / pacs.009)\n  default: true\n- name: clients:read\n  description: List and read clients (C2)\n  default: false\n- name: clients:write\n  description: Create, update, and disable clients\n  default: false\n- name:\
  \ beneficiaries:read\n  description: List and read beneficiaries\n  default: false\n- name: beneficiaries:write\n  description: Register, update, and delete beneficiaries\n  default: false\n- name: webhooks:manage\n  description: Register and manage webhooks\n  default: false\n- name: screening:read\n  description: Read the screening cases that hold your payments, their findings and RFI\n  default: false\n- name: screening:write\n  description: Answer a case RFI, upload its documents, clear findings and close the case\n  default: false\n- name: screenings:read\n  description: 'Read the on-demand screenings of Compliance → Screenings: list, report, PDF, credit'\n  default: false\n- name: screenings:write\n  description: Start, stop and delete screenings and upload their documents (each start uses a credit)\n  default: false\n- name: compliance:read\n  description: Read the compliance requests Owny sends you, their files, and the informationRequest of a wire\n  default: false\n"
source_yaml_url: https://artifacts.apis.io/owny/scopes/owny-scopes.yml
summary_line: 14 scopes
tags:
- Company
- Banking
- Payments
- Cross-Border Payments
- USD Clearing
- Wire Transfers
- ISO 20022
- Foreign Exchange
- Compliance
- Fintech
token_bound: false
token_urls: []
---
