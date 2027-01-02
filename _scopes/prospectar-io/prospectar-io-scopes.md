---
api_specs:
- filename: prospectar-io-catalogo-api-openapi.yml
  format: yaml
  label: Prospectar Catálogo API
  slug: prospectar-io-catalogo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectar-io/openapi/prospectar-io-catalogo-api-openapi.yml
- filename: prospectar-io-funil-api-openapi.yml
  format: yaml
  label: Prospectar Funil API
  slug: prospectar-io-funil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prospectar-io/openapi/prospectar-io-funil-api-openapi.yml
authorization_urls: []
description: ''
docs: https://prospectar.io/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Prospectar Scopes
name_suffix: OAuth Scopes
note: The browser OAuth (PKCE) grant issues a key with both scopes; a key created manually in Configurações → Integrações → Chaves de acesso can carry catalog:read, crm:read or both. The spec declares only an http bearer scheme, so these scopes come from the docs.
oauth_evidence: true
overview: 'Prospectar publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Prospectar API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Prospectar
provider_slug: prospectar-io
schemes: []
scope_count: 2
scope_names:
- catalog:read
- crm:read
scopes:
- description: Read the company's Catalog (plans, services and products, including hidden ones). Required by GET /v1/catalog/items and the list_catalog_items MCP tool.
  flows: []
  scope: catalog:read
- description: Read the sales Funnel stages (id, name, color, position, type). Required by GET /v1/crm/stages and the list_crm_stages MCP tool.
  flows: []
  scope: crm:read
slug: prospectar-io-scopes
source_filename: prospectar-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Prospectar OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://prospectar.io/llms-full.txt\ndocs: https://prospectar.io/api\nscopes:\n- name: catalog:read\n  description: Read the company's Catalog (plans, services and products, including hidden ones). Required by GET /v1/catalog/items and the list_catalog_items MCP tool.\n  operations:\n  - list_catalog_items\n- name: crm:read\n  description: Read the sales Funnel stages (id, name, color, position, type). Required by GET /v1/crm/stages and the list_crm_stages MCP tool.\n  operations:\n  - list_crm_stages\nnote: 'The browser OAuth (PKCE) grant issues a key with both scopes; a key created manually in Configurações → Integrações → Chaves de acesso can carry catalog:read, crm:read or both. The spec declares only an http bearer scheme, so these scopes come from the docs.'\n"
source_yaml_url: https://artifacts.apis.io/prospectar-io/scopes/prospectar-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- WhatsApp
- Sales Automation
- CRM
- Artificial Intelligence
- MCP
- Lead Generation
- Brazil
token_bound: false
token_urls: []
---
