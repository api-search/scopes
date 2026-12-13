---
api_specs:
- filename: ispbills-openapi.yml
  format: yaml
  label: ISPbills Public API
  slug: ispbills-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ispbills/openapi/ispbills-openapi.yml
authorization_urls: []
description: ''
docs: https://ispbills.com/api-guide.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ISPbills Scopes
name_suffix: OAuth Scopes
note: Scopes listed in the provider protected-resource metadata (scopes_supported). Per the integration guide, customer operations enforce customers:read / customers:write and SMS sending enforces sms:send; other v2 operations require a valid client but do not enforce separate per-operation scopes.
oauth_evidence: true
overview: 'ISPbills publishes 11 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ISPbills API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ISPbills
provider_slug: ispbills
schemes: []
scope_count: 11
scope_names:
- customers:read
- customers:write
- billing:read
- billing:write
- invoices:read
- payments:read
- payments:write
- packages:read
- reports:read
- sms:send
- whatsapp:send
scopes:
- description: ''
  flows: []
  scope: customers:read
- description: ''
  flows: []
  scope: customers:write
- description: ''
  flows: []
  scope: billing:read
- description: ''
  flows: []
  scope: billing:write
- description: ''
  flows: []
  scope: invoices:read
- description: ''
  flows: []
  scope: payments:read
- description: ''
  flows: []
  scope: payments:write
- description: ''
  flows: []
  scope: packages:read
- description: ''
  flows: []
  scope: reports:read
- description: ''
  flows: []
  scope: sms:send
- description: ''
  flows: []
  scope: whatsapp:send
slug: ispbills-scopes
source_filename: ispbills-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: searched\nsource:\n- https://app.ispbills.com/.well-known/oauth-protected-resource\n- https://ispbills.com/api-guide.md\ndocs: https://ispbills.com/api-guide.md\nscopes:\n- name: customers:read\n  enforced: true\n- name: customers:write\n  enforced: true\n- name: billing:read\n  enforced: false\n- name: billing:write\n  enforced: false\n- name: invoices:read\n  enforced: false\n- name: payments:read\n  enforced: false\n- name: payments:write\n  enforced: false\n- name: packages:read\n  enforced: false\n- name: reports:read\n  enforced: false\n- name: sms:send\n  enforced: true\n- name: whatsapp:send\n  enforced: false\nnote: Scopes listed in the provider protected-resource metadata (scopes_supported). Per the integration guide, customer operations enforce customers:read\n  / customers:write and SMS sending enforces sms:send; other v2 operations require a valid client but do not enforce separate per-operation scopes.\n"
source_yaml_url: https://artifacts.apis.io/ispbills/scopes/ispbills-scopes.yml
summary_line: 11 scopes
tags:
- Company
- ISP
- Billing
- RADIUS
- Network Operations
- Mikro Tik
- FTTH
- MCP
token_bound: false
token_urls: []
---
