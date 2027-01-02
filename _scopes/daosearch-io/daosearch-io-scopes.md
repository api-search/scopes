---
api_specs:
- filename: daosearch-io-booklists-api-openapi.yml
  format: yaml
  label: DaoSearch Booklists API
  slug: daosearch-io-booklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-booklists-api-openapi.yml
- filename: daosearch-io-books-api-openapi.yml
  format: yaml
  label: DaoSearch Books API
  slug: daosearch-io-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-books-api-openapi.yml
- filename: daosearch-io-genres-api-openapi.yml
  format: yaml
  label: DaoSearch Genres API
  slug: daosearch-io-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-genres-api-openapi.yml
- filename: daosearch-io-limits-api-openapi.yml
  format: yaml
  label: DaoSearch Limits API
  slug: daosearch-io-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-limits-api-openapi.yml
- filename: daosearch-io-me-api-openapi.yml
  format: yaml
  label: DaoSearch Me API
  slug: daosearch-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-me-api-openapi.yml
- filename: daosearch-io-rankings-api-openapi.yml
  format: yaml
  label: DaoSearch Rankings API
  slug: daosearch-io-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-rankings-api-openapi.yml
- filename: daosearch-io-search-api-openapi.yml
  format: yaml
  label: DaoSearch Search API
  slug: daosearch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-search-api-openapi.yml
- filename: daosearch-io-sources-api-openapi.yml
  format: yaml
  label: DaoSearch Sources API
  slug: daosearch-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-sources-api-openapi.yml
- filename: daosearch-io-tags-api-openapi.yml
  format: yaml
  label: DaoSearch Tags API
  slug: daosearch-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daosearch-io/openapi/daosearch-io-tags-api-openapi.yml
authorization_urls: []
description: ''
docs: https://daosearch.io/developers
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: DaoSearch Scopes
name_suffix: OAuth Scopes
note: Scope descriptions are not published; the MCP tool table suggests library covers the reader's shelves and history tools, but that mapping is not stated.
oauth_evidence: true
overview: 'DaoSearch publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the DaoSearch API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DaoSearch
provider_slug: daosearch-io
schemes: []
scope_count: 2
scope_names:
- catalog
- library
scopes:
- description: ''
  flows: []
  scope: catalog
- description: ''
  flows: []
  scope: library
slug: daosearch-io-scopes
source_filename: daosearch-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://daosearch.io/.well-known/oauth-authorization-server\ndocs: https://daosearch.io/developers\napplies_to: MCP connector (https://daosearch.io/mcp). The REST API uses a per-account Bearer API key, not OAuth.\nscopes:\n- name: catalog\n  description: null\n  source: scopes_supported in oauth-authorization-server and oauth-protected-resource\n- name: library\n  description: null\n  source: scopes_supported in oauth-authorization-server and oauth-protected-resource\nnote: Scope descriptions are not published; the MCP tool table suggests library covers the reader's shelves and history tools, but that mapping is not stated.\n"
source_yaml_url: https://artifacts.apis.io/daosearch-io/scopes/daosearch-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Books
- Web Novels
- Chinese Literature
- Search
- Rankings
- Catalog
- MCP
- Read Only
- Publishing
token_bound: false
token_urls: []
---
