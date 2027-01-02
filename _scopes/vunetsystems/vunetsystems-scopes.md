---
api_specs:
- filename: vunetsystems-openapi-generated.yml
  format: yaml
  label: VuNet Systems API
  slug: vunetsystems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vunetsystems/openapi/_ae-authored/vunetsystems-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://learn.vunetsystems.com/docs/user-guide/platform-guide/account-mgmt/identity-and-access/api-keys/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: VuNet Systems Scopes
name_suffix: OAuth Scopes
note: These are vuSmartMaps Identity & Access permissions documented on the API Keys page, not OAuth 2.0 scopes (no OAuth is documented). API keys carry the effective permissions of their owning Service Account's Roles.
oauth_evidence: true
overview: 'VuNet Systems publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the VuNet Systems API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: VuNet Systems
provider_slug: vunetsystems
schemes: []
scope_count: 4
scope_names:
- service_account:read
- service_account:write
- api_key:read
- api_key:write
scopes:
- description: Allows users to view Service Accounts and their non-sensitive metadata.
  flows: []
  scope: service_account:read
- description: Allows users to create, update, enable, disable, and delete eligible Service Accounts.
  flows: []
  scope: service_account:write
- description: Allows users to list API Keys and view their non-sensitive metadata.
  flows: []
  scope: api_key:read
- description: Allows users to create, update, rotate, and revoke API Keys.
  flows: []
  scope: api_key:write
slug: vunetsystems-scopes
source_filename: vunetsystems-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://learn.vunetsystems.com/docs/user-guide/platform-guide/account-mgmt/identity-and-access/api-keys/\ndocs: https://learn.vunetsystems.com/docs/user-guide/platform-guide/account-mgmt/identity-and-access/api-keys/\nkind: platform-permissions\nnote: These are vuSmartMaps Identity & Access permissions documented on the API Keys page, not OAuth 2.0 scopes (no OAuth is documented). API keys carry the effective permissions of their owning Service Account's Roles.\nscopes:\n- name: service_account:read\n  description: Allows users to view Service Accounts and their non-sensitive metadata.\n- name: service_account:write\n  description: Allows users to create, update, enable, disable, and delete eligible Service Accounts.\n- name: api_key:read\n  description: Allows users to list API Keys and view their non-sensitive metadata.\n- name: api_key:write\n  description: Allows users to create, update, rotate, and revoke API Keys.\n"
source_yaml_url: https://artifacts.apis.io/vunetsystems/scopes/vunetsystems-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Observability
- AIOps
- Monitoring
- Log Analytics
- Banking
- Payments
- Fintech
token_bound: false
token_urls: []
---
