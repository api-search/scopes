---
api_specs:
- filename: colacloud-us-colas-api-openapi.yml
  format: yaml
  label: COLA Cloud COLAs API
  slug: colacloud-us-colas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colacloud-us/openapi/colacloud-us-colas-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.colacloud.us/sdks/mcp-security.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: COLA Cloud Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares no oauth2 securityScheme; OAuth is a WorkOS-issued Bearer token for connected assistant apps. Grants are documented on the Assistant Security page; saved_searches:write is named in the createSavedSearch description.
oauth_evidence: true
overview: 'COLA Cloud publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the COLA Cloud API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: COLA Cloud
provider_slug: colacloud-us
schemes: []
scope_count: 5
scope_names:
- colas:read
- permittees:read
- open_data:read
- usage:read
- saved_searches:write
scopes:
- description: COLA searches, detail fetches, and barcode lookups
  flows: []
  scope: colas:read
- description: Permittee searches and detail fetches
  flows: []
  scope: permittees:read
- description: TTB processing-time metadata
  flows: []
  scope: open_data:read
- description: Usage and quota status
  flows: []
  scope: usage:read
- description: OAuth callers must have the `saved_searches:write` scope (createSavedSearch).
  flows: []
  scope: saved_searches:write
slug: colacloud-us-scopes
source_filename: colacloud-us-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: searched\nsource:\n- https://docs.colacloud.us/sdks/mcp-security.md\n- openapi/colacloud-us-openapi.yml\ndocs: https://docs.colacloud.us/sdks/mcp-security.md\nnote: The OpenAPI declares no oauth2 securityScheme; OAuth is a WorkOS-issued Bearer token for connected assistant\n  apps. Grants are documented on the Assistant Security page; saved_searches:write is named in the createSavedSearch\n  description.\nscopes:\n- name: colas:read\n  description: COLA searches, detail fetches, and barcode lookups\n  operations:\n  - listColas\n  - getCola\n  - lookupBarcode\n- name: permittees:read\n  description: Permittee searches and detail fetches\n  operations:\n  - listPermittees\n  - getPermittee\n- name: open_data:read\n  description: TTB processing-time metadata\n- name: usage:read\n  description: Usage and quota status\n  operations:\n  - getUsage\n- name: saved_searches:write\n  description: OAuth callers must have the `saved_searches:write` scope\
  \ (createSavedSearch).\n  operations:\n  - createSavedSearch\n  source: openapi/colacloud-us-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/colacloud-us/scopes/colacloud-us-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Data
- Alcohol
- Compliance
- Open Data
token_bound: false
token_urls: []
---
