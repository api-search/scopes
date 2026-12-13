---
api_specs:
- filename: honeybook-projects-api-openapi.yml
  format: yaml
  label: HoneyBook Projects API
  slug: honeybook-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-projects-api-openapi.yml
- filename: honeybook-contacts-api-openapi.yml
  format: yaml
  label: HoneyBook Contacts API
  slug: honeybook-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-contacts-api-openapi.yml
- filename: honeybook-pipeline-api-openapi.yml
  format: yaml
  label: HoneyBook Pipeline API
  slug: honeybook-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-pipeline-api-openapi.yml
- filename: honeybook-workspaces-api-openapi.yml
  format: yaml
  label: HoneyBook Workspaces API
  slug: honeybook-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-workspaces-api-openapi.yml
- filename: honeybook-companies-api-openapi.yml
  format: yaml
  label: HoneyBook Companies API
  slug: honeybook-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-companies-api-openapi.yml
- filename: honeybook-event-types-api-openapi.yml
  format: yaml
  label: HoneyBook Event types API
  slug: honeybook-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-event-types-api-openapi.yml
- filename: honeybook-inquiries-api-openapi.yml
  format: yaml
  label: HoneyBook Inquiries API
  slug: honeybook-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-inquiries-api-openapi.yml
- filename: honeybook-projecttypes-api-openapi.yml
  format: yaml
  label: HoneyBook Project Types API
  slug: honeybook-projecttypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-projecttypes-api-openapi.yml
- filename: honeybook-webhooks-api-openapi.yml
  format: yaml
  label: HoneyBook Webhooks API
  slug: honeybook-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-webhooks-api-openapi.yml
- filename: honeybook-custom-fields-api-openapi.yml
  format: yaml
  label: HoneyBook Custom Fields API
  slug: honeybook-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-custom-fields-api-openapi.yml
- filename: honeybook-lead-sources-api-openapi.yml
  format: yaml
  label: HoneyBook Lead Sources API
  slug: honeybook-lead-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybook/openapi/honeybook-lead-sources-api-openapi.yml
authorization_urls:
- https://api.honeybook.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: HoneyBook Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'HoneyBook publishes 14 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the HoneyBook API on a user''s behalf.


  Tokens are issued from https://api.honeybook.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HoneyBook
provider_slug: honeybook
schemes:
- description: Third-party integration guides reference OAuth 2.0 against api.honeybook.com, but are inconsistent on the exact token endpoint and grant type and are not independently verifiable. Modeled here as an authorization-code flow with refresh tokens, the most common pattern for a user-data platform of this kind; treat as unverified.
  flows:
  - authorizationUrl: https://api.honeybook.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.honeybook.com/oauth/token
  name: oauth2
  source: openapi/honeybook-openapi.yml
scope_count: 14
scope_names:
- clients.read
- clients.write
- contracts.read
- contracts.write
- invoices.read
- invoices.write
- payments.read
- projects.read
- projects.write
- proposals.read
- proposals.write
- scheduler.read
- scheduler.write
- webhooks.write
scopes:
- description: Read clients and inquiries.
  flows:
  - authorizationCode
  scope: clients.read
- description: Create and update clients and inquiries.
  flows:
  - authorizationCode
  scope: clients.write
- description: Read contracts.
  flows:
  - authorizationCode
  scope: contracts.read
- description: Create contracts.
  flows:
  - authorizationCode
  scope: contracts.write
- description: Read invoices.
  flows:
  - authorizationCode
  scope: invoices.read
- description: Create invoices.
  flows:
  - authorizationCode
  scope: invoices.write
- description: Read payments.
  flows:
  - authorizationCode
  scope: payments.read
- description: Read projects and pipeline stage.
  flows:
  - authorizationCode
  scope: projects.read
- description: Create and update projects.
  flows:
  - authorizationCode
  scope: projects.write
- description: Read proposals.
  flows:
  - authorizationCode
  scope: proposals.read
- description: Create proposals.
  flows:
  - authorizationCode
  scope: proposals.write
- description: Read session types and bookings.
  flows:
  - authorizationCode
  scope: scheduler.read
- description: Create bookings.
  flows:
  - authorizationCode
  scope: scheduler.write
- description: Manage webhook subscriptions.
  flows:
  - authorizationCode
  scope: webhooks.write
slug: honeybook-scopes
source_filename: honeybook-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/honeybook-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/honeybook-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.honeybook.com/oauth/authorize\n    tokenUrl: https://api.honeybook.com/oauth/token\n  description: Third-party integration guides reference OAuth 2.0 against api.honeybook.com,\n    but are inconsistent on the exact token endpoint and grant type and are not independently\n    verifiable. Modeled here as an authorization-code flow with refresh tokens, the most common\n    pattern for a user-data platform of this kind; treat as unverified.\nscopes:\n- scope: clients.read\n  description: Read clients and inquiries.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: clients.write\n  description: Create and update clients and inquiries.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope:\
  \ contracts.read\n  description: Read contracts.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: contracts.write\n  description: Create contracts.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: invoices.read\n  description: Read invoices.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: invoices.write\n  description: Create invoices.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: payments.read\n  description: Read payments.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: projects.read\n  description: Read projects and pipeline stage.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: projects.write\n  description: Create and update projects.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: proposals.read\n\
  \  description: Read proposals.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: proposals.write\n  description: Create proposals.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: scheduler.read\n  description: Read session types and bookings.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: scheduler.write\n  description: Create bookings.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n- scope: webhooks.write\n  description: Manage webhook subscriptions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/honeybook-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/honeybook/scopes/honeybook-scopes.yml
summary_line: 14 scopes · authorizationCode
tags:
- CRM
- Clientflow
- Proposals
- Contracts
- Invoicing
- Payments
- Scheduling
- Creative Entrepreneurs
- Small Business
token_bound: false
token_urls:
- https://api.honeybook.com/oauth/token
---
