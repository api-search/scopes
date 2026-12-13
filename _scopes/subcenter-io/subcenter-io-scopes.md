---
api_specs:
- filename: subcenter-io-activity-api-openapi.yml
  format: yaml
  label: SubCenter.io Activity API
  slug: subcenter-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-activity-api-openapi.yml
- filename: subcenter-io-clients-api-openapi.yml
  format: yaml
  label: SubCenter.io Clients API
  slug: subcenter-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-clients-api-openapi.yml
- filename: subcenter-io-exports-api-openapi.yml
  format: yaml
  label: SubCenter.io Exports API
  slug: subcenter-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-exports-api-openapi.yml
- filename: subcenter-io-invoices-api-openapi.yml
  format: yaml
  label: SubCenter.io Invoices API
  slug: subcenter-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-invoices-api-openapi.yml
- filename: subcenter-io-people-api-openapi.yml
  format: yaml
  label: SubCenter.io People API
  slug: subcenter-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-people-api-openapi.yml
- filename: subcenter-io-seats-api-openapi.yml
  format: yaml
  label: SubCenter.io Seats API
  slug: subcenter-io-seats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-seats-api-openapi.yml
- filename: subcenter-io-tools-api-openapi.yml
  format: yaml
  label: SubCenter.io Tools API
  slug: subcenter-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-tools-api-openapi.yml
- filename: subcenter-io-webhooks-api-openapi.yml
  format: yaml
  label: SubCenter.io Webhooks API
  slug: subcenter-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-webhooks-api-openapi.yml
- filename: subcenter-io-workspace-api-openapi.yml
  format: yaml
  label: SubCenter.io Workspace API
  slug: subcenter-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subcenter-io/openapi/subcenter-io-workspace-api-openapi.yml
authorization_urls:
- https://subcenter.io/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: SubCenter.io Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SubCenter.io publishes 7 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SubCenter.io API on a user''s behalf.


  Tokens are issued from https://subcenter.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SubCenter.io
provider_slug: subcenter-io
schemes:
- description: Authorization code with PKCE (S256). Clients can register themselves at /oauth/register.
  flows:
  - authorizationUrl: https://subcenter.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://subcenter.io/oauth/token
  name: oauth2
  source: openapi/subcenter-io-openapi.json
scope_count: 7
scope_names:
- clients:write
- exports
- invoices:write
- people:write
- read
- tools:write
- webhooks
scopes:
- description: Add, rename and archive clients (admins)
  flows:
  - authorizationCode
  scope: clients:write
- description: Prepare downloads of invoices and workspace data (admins)
  flows:
  - authorizationCode
  scope: exports
- description: Upload, confirm and dismiss invoices
  flows:
  - authorizationCode
  scope: invoices:write
- description: Invite, offboard and remove people, change roles (admins)
  flows:
  - authorizationCode
  scope: people:write
- description: Read tools, invoices, people, clients, reports and activity
  flows:
  - authorizationCode
  scope: read
- description: Add, change and cancel tools, assign seats
  flows:
  - authorizationCode
  scope: tools:write
- description: Manage webhook endpoints (admins)
  flows:
  - authorizationCode
  scope: webhooks
slug: subcenter-io-scopes
source_filename: subcenter-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/subcenter-io-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/subcenter-io-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://subcenter.io/oauth/authorize\n    tokenUrl: https://subcenter.io/oauth/token\n  description: Authorization code with PKCE (S256). Clients can register themselves at /oauth/register.\nscopes:\n- scope: clients:write\n  description: Add, rename and archive clients (admins)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/subcenter-io-openapi.json\n- scope: exports\n  description: Prepare downloads of invoices and workspace data (admins)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/subcenter-io-openapi.json\n- scope: invoices:write\n  description: Upload, confirm and dismiss invoices\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/subcenter-io-openapi.json\n- scope: people:write\n  description: Invite, offboard and remove people,\
  \ change roles (admins)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/subcenter-io-openapi.json\n- scope: read\n  description: Read tools, invoices, people, clients, reports and activity\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/subcenter-io-openapi.json\n- scope: tools:write\n  description: Add, change and cancel tools, assign seats\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/subcenter-io-openapi.json\n- scope: webhooks\n  description: Manage webhook endpoints (admins)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/subcenter-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/subcenter-io/scopes/subcenter-io-scopes.yml
summary_line: 7 scopes · authorizationCode
tags:
- Team Expense Tracking
- Privacy
token_bound: false
token_urls:
- https://subcenter.io/oauth/token
---
