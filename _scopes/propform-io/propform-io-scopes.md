---
api_specs:
- filename: propform-io-openapi-generated.yml
  format: yaml
  label: propform REST API
  slug: propform-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propform-io/openapi/_ae-authored/propform-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://propform.io/en/docs/referenz/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: propform Scopes
name_suffix: OAuth Scopes
note: Scope strings from the served protected-resource / authorization-server metadata; descriptions from the MCP docs permissions table. The docs also list onOffice search-profile, file and relation permissions that are not advertised as separate scope strings in the metadata.
oauth_evidence: true
overview: 'propform publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the propform API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: propform
provider_slug: propform-io
schemes: []
scope_count: 5
scope_names:
- forms:read
- forms:write
- submissions:read
- staff:manage
- offline_access
scopes:
- description: 'Read forms (always on): forms, fields, rules, e-mail settings, PDF templates, statistics (numbers only), onOffice field configuration, help documentation'
  flows: []
  scope: forms:read
- description: 'Create and change forms: create, change, copy, activate/deactivate forms; fields; rules; PDF templates, letterheads, account design; folders, groups, webhooks; restore backups'
  flows: []
  scope: forms:write
- description: 'Read submissions: list submissions and read individual submissions with all values (off by default)'
  flows: []
  scope: submissions:read
- description: 'Manage staff area: create, change, remove staff members and groups and import them from onOffice (off by default)'
  flows: []
  scope: staff:manage
- description: Technical scope accepted for renewing the connection; grants no rights and does not appear on the consent page
  flows: []
  scope: offline_access
slug: propform-io-scopes
source_filename: propform-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://propform.io/.well-known/oauth-protected-resource\n- https://propform.io/en/docs/referenz/mcp\ndocs: https://propform.io/en/docs/referenz/mcp\nscopes:\n- name: forms:read\n  description: 'Read forms (always on): forms, fields, rules, e-mail settings, PDF templates, statistics (numbers only), onOffice field configuration, help documentation'\n- name: forms:write\n  description: 'Create and change forms: create, change, copy, activate/deactivate forms; fields; rules; PDF templates, letterheads, account design; folders, groups, webhooks; restore backups'\n- name: submissions:read\n  description: 'Read submissions: list submissions and read individual submissions with all values (off by default)'\n- name: staff:manage\n  description: 'Manage staff area: create, change, remove staff members and groups and import them from onOffice (off by default)'\n- name: offline_access\n  description: Technical scope accepted for renewing\
  \ the connection; grants no rights and does not appear on the consent page\nnote: Scope strings from the served protected-resource / authorization-server metadata; descriptions from the MCP docs permissions table. The docs also list onOffice search-profile, file and relation permissions that are not advertised as separate scope strings in the metadata.\n"
source_yaml_url: https://artifacts.apis.io/propform-io/scopes/propform-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Forms
- Real Estate
- On Office
- CRM
- PDF
- E-Signature
- MCP
- Webhook
- Germany
token_bound: false
token_urls: []
---
