---
api_specs:
- filename: 101domain-com-openapi-generated.yml
  format: yaml
  label: 101domain API
  slug: 101domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/101domain-com/openapi/_ae-authored/101domain-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://help.101domain.com/kb/api-key-scopes-and-permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: 101domain Scopes
name_suffix: OAuth Scopes
note: Scopes are assigned to an API key at creation and cannot be added afterwards; MCP tools inherit the key scopes. A key with no scopes can only reach a limited set of endpoints such as domain availability and TLD information. The DNS write-endpoints page spells the write scope `dns_write` while the scopes page lists `dns:write`; both are recorded as published.
oauth_evidence: true
overview: '101domain publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the 101domain API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: 101domain
provider_slug: 101domain-com
schemes: []
scope_count: 10
scope_names:
- account:read
- account:write
- domains:read
- domains:write
- dns:read
- dns:write
- products:read
- products:write
- finance:read
- finance:write
scopes:
- description: Read account data such as users.
  flows: []
  scope: account:read
- description: Write account data.
  flows: []
  scope: account:write
- description: Read domains in the account.
  flows: []
  scope: domains:read
- description: Modify domains, including web forwarding.
  flows: []
  scope: domains:write
- description: Read DNS records and nameservers.
  flows: []
  scope: dns:read
- description: Create, edit and delete DNS records and replace nameservers (written `dns_write` on the DNS write-endpoints page).
  flows: []
  scope: dns:write
- description: Read product information.
  flows: []
  scope: products:read
- description: Write product data.
  flows: []
  scope: products:write
- description: Read balance, orders, invoices and transactions.
  flows: []
  scope: finance:read
- description: Write finance data.
  flows: []
  scope: finance:write
slug: 101domain-com-scopes
source_filename: 101domain-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: 101domain API key scopes\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://help.101domain.com/kb/api-key-scopes-and-permissions\ndocs: https://help.101domain.com/kb/api-key-scopes-and-permissions\nnote: Scopes are assigned to an API key at creation and cannot be added afterwards; MCP tools inherit the key scopes. A key with no scopes can only reach a limited set of endpoints such as domain availability and TLD information. The DNS write-endpoints page spells the write scope `dns_write` while the scopes page lists `dns:write`; both are recorded as published.\nscopes:\n- name: account:read\n  description: Read account data such as users.\n- name: account:write\n  description: Write account data.\n- name: domains:read\n  description: Read domains in the account.\n- name: domains:write\n  description: Modify domains, including web forwarding.\n- name: dns:read\n  description: Read DNS records and nameservers.\n- name: dns:write\n  description: Create, edit and delete\
  \ DNS records and replace nameservers (written `dns_write` on the DNS write-endpoints page).\n- name: products:read\n  description: Read product information.\n- name: products:write\n  description: Write product data.\n- name: finance:read\n  description: Read balance, orders, invoices and transactions.\n- name: finance:write\n  description: Write finance data.\n"
source_yaml_url: https://artifacts.apis.io/101domain-com/scopes/101domain-com-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Domains
- Domain Registrar
- DNS
- Brand Protection
- MCP
- Registrar
token_bound: false
token_urls: []
---
