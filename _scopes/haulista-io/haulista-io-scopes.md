---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Haulista Scopes
name_suffix: OAuth Scopes
note: Scope names are verbatim from the published scopes_supported lists; the descriptions are ours, inferred from the scope names and the documented tool list (the provider publishes no scope reference page). The 401 challenge on the MCP endpoint requests account:read equipment:read loading_plans:read loading_plans:write offline_access.
oauth_evidence: true
overview: 'Haulista publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Haulista API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Haulista
provider_slug: haulista-io
schemes: []
scope_count: 7
scope_names:
- openid
- email
- account:read
- equipment:read
- loading_plans:read
- loading_plans:write
- offline_access
scopes:
- description: OpenID Connect identity.
  flows: []
  scope: openid
- description: User email address.
  flows: []
  scope: email
- description: Read account context (get_profile, get_account).
  flows: []
  scope: account:read
- description: Read saved equipment (list_equipment, get_equipment).
  flows: []
  scope: equipment:read
- description: Read saved loading plans (list_loading_plans, get_loading_plan).
  flows: []
  scope: loading_plans:read
- description: Create, update, relabel and delete loading plans.
  flows: []
  scope: loading_plans:write
- description: Refresh tokens.
  flows: []
  scope: offline_access
slug: haulista-io-scopes
source_filename: haulista-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.haulista.io/.well-known/oauth-protected-resource\n- https://haulista.io/.well-known/oauth-authorization-server\ndocs: null\nnote: Scope names are verbatim from the published scopes_supported lists; the descriptions are ours, inferred from\n  the scope names and the documented tool list (the provider publishes no scope reference page). The 401 challenge\n  on the MCP endpoint requests account:read equipment:read loading_plans:read loading_plans:write offline_access.\nscopes:\n- name: openid\n  description: OpenID Connect identity.\n  description_source: inferred\n- name: email\n  description: User email address.\n  description_source: inferred\n- name: account:read\n  description: Read account context (get_profile, get_account).\n  description_source: inferred\n- name: equipment:read\n  description: Read saved equipment (list_equipment, get_equipment).\n  description_source: inferred\n- name: loading_plans:read\n\
  \  description: Read saved loading plans (list_loading_plans, get_loading_plan).\n  description_source: inferred\n- name: loading_plans:write\n  description: Create, update, relabel and delete loading plans.\n  description_source: inferred\n- name: offline_access\n  description: Refresh tokens.\n  description_source: inferred\n"
source_yaml_url: https://artifacts.apis.io/haulista-io/scopes/haulista-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Logistics
- Load Planning
- Transportation
- Freight
- MCP
- Supply Chain
- Trucking
token_bound: false
token_urls: []
---
