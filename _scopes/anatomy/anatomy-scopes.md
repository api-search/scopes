---
api_specs:
- filename: anatomy-authentication-api-openapi.yml
  format: yaml
  label: Anatomy Authentication API
  slug: anatomy-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-authentication-api-openapi.yml
- filename: anatomy-bank-applications-api-openapi.yml
  format: yaml
  label: Anatomy Bank Applications API
  slug: anatomy-bank-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-bank-applications-api-openapi.yml
- filename: anatomy-businesses-api-openapi.yml
  format: yaml
  label: Anatomy Businesses API
  slug: anatomy-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-businesses-api-openapi.yml
- filename: anatomy-checks-api-openapi.yml
  format: yaml
  label: Anatomy Checks API
  slug: anatomy-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-checks-api-openapi.yml
- filename: anatomy-deposits-api-openapi.yml
  format: yaml
  label: Anatomy Deposits API
  slug: anatomy-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-deposits-api-openapi.yml
- filename: anatomy-document-sets-api-openapi.yml
  format: yaml
  label: Anatomy Document Sets API
  slug: anatomy-document-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-document-sets-api-openapi.yml
- filename: anatomy-documents-api-openapi.yml
  format: yaml
  label: Anatomy Documents API
  slug: anatomy-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-documents-api-openapi.yml
- filename: anatomy-patient-payments-api-openapi.yml
  format: yaml
  label: Anatomy Patient payments API
  slug: anatomy-patient-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-patient-payments-api-openapi.yml
- filename: anatomy-received-payments-api-openapi.yml
  format: yaml
  label: Anatomy Received payments API
  slug: anatomy-received-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-received-payments-api-openapi.yml
- filename: anatomy-remit-claims-api-openapi.yml
  format: yaml
  label: Anatomy Remit claims API
  slug: anatomy-remit-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-remit-claims-api-openapi.yml
- filename: anatomy-remits-api-openapi.yml
  format: yaml
  label: Anatomy Remits API
  slug: anatomy-remits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-remits-api-openapi.yml
- filename: anatomy-tasks-api-openapi.yml
  format: yaml
  label: Anatomy Tasks API
  slug: anatomy-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-tasks-api-openapi.yml
- filename: anatomy-users-api-openapi.yml
  format: yaml
  label: Anatomy Users API
  slug: anatomy-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-users-api-openapi.yml
- filename: anatomy-webhooks-api-openapi.yml
  format: yaml
  label: Anatomy Webhooks API
  slug: anatomy-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anatomy/openapi/anatomy-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://apidocs.anatomy.com/guides/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Anatomy Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to an API key created in the Anatomy app (Settings -> Data Integrations -> API Keys); the token carries every scope the key held when minted, and a scope field in the token request is ignored. The OpenAPI security scheme is declared as apiKey (Authorization header) while each operation carries x-required-scope. business:create and webhook-event-type:list appear only in the spec.
oauth_evidence: true
overview: 'Anatomy publishes 22 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Anatomy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Anatomy
provider_slug: anatomy
schemes: []
scope_count: 22
scope_names:
- bank-application:read
- business:create
- business:list
- business:read
- checks:read
- claims:read
- deposits:read
- document-sets:read
- documents:read
- documents:write
- files:read
- patient-payments:read
- received-payments:read
- received-payments:write
- remits:read
- remits:write
- tasks:read
- tasks:write
- users:create
- users:delete
- users:list
- webhook-event-type:list
scopes:
- description: Read the bank application of a business
  flows: []
  scope: bank-application:read
- description: Declared as x-required-scope in the OpenAPI; not listed on the Authentication guide scope table.
  flows: []
  scope: business:create
- description: List the businesses your integration can reach
  flows: []
  scope: business:list
- description: Read one business
  flows: []
  scope: business:read
- description: List checks, and read one check
  flows: []
  scope: checks:read
- description: List claims, and list the claims on a remit
  flows: []
  scope: claims:read
- description: List deposits, read one deposit, and list the received payments on a deposit
  flows: []
  scope: deposits:read
- description: List document sets, read one document set, and list the documents in it
  flows: []
  scope: document-sets:read
- description: List documents, read one document, and read the pages of a document
  flows: []
  scope: documents:read
- description: Create a document set
  flows: []
  scope: documents:write
- description: 'Download files: the 835 of a remit or a patient payment, the 835 PDF of a remit, the PDF of a document, and the file of a document set'
  flows: []
  scope: files:read
- description: List patient payments, and read one patient payment
  flows: []
  scope: patient-payments:read
- description: List received payments, and read one received payment
  flows: []
  scope: received-payments:read
- description: Match a received payment to a remit, unmatch it, and mark a remit as not a match for it
  flows: []
  scope: received-payments:write
- description: List remits and read one remit
  flows: []
  scope: remits:read
- description: Post one remit, post remits in bulk, and unpost a remit
  flows: []
  scope: remits:write
- description: List tasks, and read one task
  flows: []
  scope: tasks:read
- description: Update a task
  flows: []
  scope: tasks:write
- description: Invite a user, and send the invitation again
  flows: []
  scope: users:create
- description: Remove a user
  flows: []
  scope: users:delete
- description: List the users of a business
  flows: []
  scope: users:list
- description: Declared as x-required-scope in the OpenAPI; not listed on the Authentication guide scope table.
  flows: []
  scope: webhook-event-type:list
slug: anatomy-scopes
source_filename: anatomy-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://apidocs.anatomy.com/guides/authentication\ndocs: https://apidocs.anatomy.com/guides/authentication\nname: Anatomy Platform API scopes\ngrant: client_credentials\nscope_count: 22\nnote: Scopes are attached to an API key created in the Anatomy app (Settings -> Data Integrations -> API Keys);\n  the token carries every scope the key held when minted, and a scope field in the token request is ignored. The\n  OpenAPI security scheme is declared as apiKey (Authorization header) while each operation carries x-required-scope.\n  business:create and webhook-event-type:list appear only in the spec.\nscopes:\n- name: bank-application:read\n  description: Read the bank application of a business\n  operations:\n  - get_bank_applications\n  documented: true\n- name: business:create\n  description: Declared as x-required-scope in the OpenAPI; not listed on the Authentication guide scope table.\n  operations:\n  - create_business\n\
  \  documented: false\n- name: business:list\n  description: List the businesses your integration can reach\n  operations:\n  - list_businesses\n  documented: true\n- name: business:read\n  description: Read one business\n  operations:\n  - get_business\n  documented: true\n- name: checks:read\n  description: List checks, and read one check\n  operations:\n  - list_checks\n  - get_check\n  documented: true\n- name: claims:read\n  description: List claims, and list the claims on a remit\n  operations:\n  - list_remit_claims\n  documented: true\n- name: deposits:read\n  description: List deposits, read one deposit, and list the received payments on a deposit\n  operations:\n  - list_deposits\n  - get_deposit\n  - list_deposit_received_payments\n  documented: true\n- name: document-sets:read\n  description: List document sets, read one document set, and list the documents in it\n  operations:\n  - list_document_sets\n  - get_document_set\n  - list_document_set_documents\n  documented: true\n\
  - name: documents:read\n  description: List documents, read one document, and read the pages of a document\n  operations:\n  - list_documents\n  - get_document\n  - list_document_pages\n  documented: true\n- name: documents:write\n  description: Create a document set\n  operations:\n  - create_document_set\n  documented: true\n- name: files:read\n  description: 'Download files: the 835 of a remit or a patient payment, the 835 PDF of a remit, the PDF of a document,\n    and the file of a document set'\n  operations:\n  - get_remit_835\n  - get_remit_835_pdf\n  - get_patient_payment_835\n  - get_document_set_file\n  - get_document_pdf\n  documented: true\n- name: patient-payments:read\n  description: List patient payments, and read one patient payment\n  operations:\n  - list_patient_payments\n  - get_patient_payment\n  documented: true\n- name: received-payments:read\n  description: List received payments, and read one received payment\n  operations:\n  - list_received_payments\n  - get_received_payment\n\
  \  documented: true\n- name: received-payments:write\n  description: Match a received payment to a remit, unmatch it, and mark a remit as not a match for it\n  operations:\n  - match_received_payment\n  - unmatch_received_payment\n  - mark_received_payment_not_a_match\n  documented: true\n- name: remits:read\n  description: List remits and read one remit\n  operations:\n  - list_remits\n  - get_remit\n  documented: true\n- name: remits:write\n  description: Post one remit, post remits in bulk, and unpost a remit\n  operations:\n  - post_remit\n  - unpost_remit\n  - post_remits\n  documented: true\n- name: tasks:read\n  description: List tasks, and read one task\n  operations:\n  - list_tasks\n  - get_task\n  documented: true\n- name: tasks:write\n  description: Update a task\n  operations:\n  - update_task\n  documented: true\n- name: users:create\n  description: Invite a user, and send the invitation again\n  operations:\n  - create_user\n  - reinvite_user\n  documented: true\n- name:\
  \ users:delete\n  description: Remove a user\n  operations:\n  - remove_user\n  documented: true\n- name: users:list\n  description: List the users of a business\n  operations:\n  - list_users\n  documented: true\n- name: webhook-event-type:list\n  description: Declared as x-required-scope in the OpenAPI; not listed on the Authentication guide scope table.\n  operations:\n  - list_webhook_event_types\n  documented: false\n"
source_yaml_url: https://artifacts.apis.io/anatomy/scopes/anatomy-scopes.yml
summary_line: 22 scopes
tags:
- Company
- Healthcare
- Fintech
- Revenue Cycle Management
- Reconciliation
- Payments
- Medical Billing
token_bound: false
token_urls: []
---
