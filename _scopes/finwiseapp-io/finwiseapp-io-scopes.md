---
api_specs:
- filename: finwiseapp-io-openapi-generated.yml
  format: yaml
  label: FinWise API
  slug: finwiseapp-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finwiseapp-io/openapi/_ae-authored/finwiseapp-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://finwiseapp.io/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: FinWise Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'FinWise publishes 18 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the FinWise API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FinWise
provider_slug: finwiseapp-io
schemes: []
scope_count: 18
scope_names:
- accounts:read
- transactions:read
- budgets:read
- networth:read
- categories:read
- tags:read
- merchants:read
- accounts:write
- transactions:write
- budgets:write
- categories:write
- tags:write
- merchants:write
- accounts:delete
- transactions:delete
- categories:delete
- tags:delete
- merchants:delete
scopes:
- description: Default view scope (on unless the user turns it off).
  flows: []
  scope: accounts:read
- description: Default view scope (on unless the user turns it off).
  flows: []
  scope: transactions:read
- description: Default view scope (on unless the user turns it off).
  flows: []
  scope: budgets:read
- description: Default view scope (on unless the user turns it off).
  flows: []
  scope: networth:read
- description: Default view scope (on unless the user turns it off).
  flows: []
  scope: categories:read
- description: Default view scope (on unless the user turns it off).
  flows: []
  scope: tags:read
- description: Default view scope (on unless the user turns it off).
  flows: []
  scope: merchants:read
- description: Opt-in write scope (off until ticked in the app).
  flows: []
  scope: accounts:write
- description: Opt-in write scope (off until ticked in the app).
  flows: []
  scope: transactions:write
- description: Opt-in write scope (off until ticked in the app).
  flows: []
  scope: budgets:write
- description: Opt-in write scope (off until ticked in the app).
  flows: []
  scope: categories:write
- description: Opt-in write scope (off until ticked in the app).
  flows: []
  scope: tags:write
- description: Opt-in write scope (off until ticked in the app).
  flows: []
  scope: merchants:write
- description: Advertised in scopes_supported of the authorization-server metadata; not described in the docs.
  flows: []
  scope: accounts:delete
- description: Advertised in scopes_supported of the authorization-server metadata; not described in the docs.
  flows: []
  scope: transactions:delete
- description: Advertised in scopes_supported of the authorization-server metadata; not described in the docs.
  flows: []
  scope: categories:delete
- description: Advertised in scopes_supported of the authorization-server metadata; not described in the docs.
  flows: []
  scope: tags:delete
- description: Advertised in scopes_supported of the authorization-server metadata; not described in the docs.
  flows: []
  scope: merchants:delete
slug: finwiseapp-io-scopes
source_filename: finwiseapp-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://api.finwiseapp.io/.well-known/oauth-authorization-server\n- https://api.finwiseapp.io/.well-known/oauth-protected-resource\n- https://finwiseapp.io/llms.txt\ndocs: https://finwiseapp.io/llms.txt\napplies_to: MCP server (OAuth 2.0). The REST API uses personal API keys (read-only or Full access), not OAuth scopes.\nscopes:\n- name: accounts:read\n  kind: read\n  resource: accounts\n  default: true\n  description: Default view scope (on unless the user turns it off).\n- name: transactions:read\n  kind: read\n  resource: transactions\n  default: true\n  description: Default view scope (on unless the user turns it off).\n- name: budgets:read\n  kind: read\n  resource: budgets\n  default: true\n  description: Default view scope (on unless the user turns it off).\n- name: networth:read\n  kind: read\n  resource: networth\n  default: true\n  description: Default view scope (on unless the user turns it off).\n- name: categories:read\n\
  \  kind: read\n  resource: categories\n  default: true\n  description: Default view scope (on unless the user turns it off).\n- name: tags:read\n  kind: read\n  resource: tags\n  default: true\n  description: Default view scope (on unless the user turns it off).\n- name: merchants:read\n  kind: read\n  resource: merchants\n  default: true\n  description: Default view scope (on unless the user turns it off).\n- name: accounts:write\n  kind: write\n  resource: accounts\n  default: false\n  description: Opt-in write scope (off until ticked in the app).\n- name: transactions:write\n  kind: write\n  resource: transactions\n  default: false\n  description: Opt-in write scope (off until ticked in the app).\n- name: budgets:write\n  kind: write\n  resource: budgets\n  default: false\n  description: Opt-in write scope (off until ticked in the app).\n- name: categories:write\n  kind: write\n  resource: categories\n  default: false\n  description: Opt-in write scope (off until ticked in the app).\n\
  - name: tags:write\n  kind: write\n  resource: tags\n  default: false\n  description: Opt-in write scope (off until ticked in the app).\n- name: merchants:write\n  kind: write\n  resource: merchants\n  default: false\n  description: Opt-in write scope (off until ticked in the app).\n- name: accounts:delete\n  kind: delete\n  resource: accounts\n  default: false\n  description: Advertised in scopes_supported of the authorization-server metadata; not described in the docs.\n- name: transactions:delete\n  kind: delete\n  resource: transactions\n  default: false\n  description: Advertised in scopes_supported of the authorization-server metadata; not described in the docs.\n- name: categories:delete\n  kind: delete\n  resource: categories\n  default: false\n  description: Advertised in scopes_supported of the authorization-server metadata; not described in the docs.\n- name: tags:delete\n  kind: delete\n  resource: tags\n  default: false\n  description: Advertised in scopes_supported of the\
  \ authorization-server metadata; not described in the docs.\n- name: merchants:delete\n  kind: delete\n  resource: merchants\n  default: false\n  description: Advertised in scopes_supported of the authorization-server metadata; not described in the docs.\n"
source_yaml_url: https://artifacts.apis.io/finwiseapp-io/scopes/finwiseapp-io-scopes.yml
summary_line: 18 scopes
tags:
- Personal Finance
- Budgeting
- Net Worth
- Banking
- Open Banking
- MCP
- South Africa
- Fintech
token_bound: false
token_urls: []
---
