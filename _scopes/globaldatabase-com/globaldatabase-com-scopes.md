---
api_specs:
- filename: globaldatabase-com-autocomplete-api-openapi.yml
  format: yaml
  label: Global Database Autocomplete API
  slug: globaldatabase-com-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-autocomplete-api-openapi.yml
- filename: globaldatabase-com-company-by-linkedin-api-openapi.yml
  format: yaml
  label: Global Database Company By Linkedin API
  slug: globaldatabase-com-company-by-linkedin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-company-by-linkedin-api-openapi.yml
- filename: globaldatabase-com-company-by-url-api-openapi.yml
  format: yaml
  label: Global Database Company By Url API
  slug: globaldatabase-com-company-by-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-company-by-url-api-openapi.yml
- filename: globaldatabase-com-company-details-api-openapi.yml
  format: yaml
  label: Global Database Company Details API
  slug: globaldatabase-com-company-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-company-details-api-openapi.yml
- filename: globaldatabase-com-company-financials-api-openapi.yml
  format: yaml
  label: Global Database Company Financials API
  slug: globaldatabase-com-company-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-company-financials-api-openapi.yml
- filename: globaldatabase-com-company-ownership-api-openapi.yml
  format: yaml
  label: Global Database Company Ownership API
  slug: globaldatabase-com-company-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-company-ownership-api-openapi.yml
- filename: globaldatabase-com-fastapi-api-openapi.yml
  format: yaml
  label: Global Database Fast API
  slug: globaldatabase-com-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-fastapi-api-openapi.yml
- filename: globaldatabase-com-health-api-openapi.yml
  format: yaml
  label: Global Database Health API
  slug: globaldatabase-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-health-api-openapi.yml
- filename: globaldatabase-com-nomenclature-api-openapi.yml
  format: yaml
  label: Global Database Nomenclature API
  slug: globaldatabase-com-nomenclature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-nomenclature-api-openapi.yml
- filename: globaldatabase-com-oauth-api-openapi.yml
  format: yaml
  label: Global Database OAuth API
  slug: globaldatabase-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-oauth-api-openapi.yml
- filename: globaldatabase-com-playground-api-openapi.yml
  format: yaml
  label: Global Database Playground API
  slug: globaldatabase-com-playground-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-playground-api-openapi.yml
- filename: globaldatabase-com-prospecting-api-openapi.yml
  format: yaml
  label: Global Database Prospecting API
  slug: globaldatabase-com-prospecting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-prospecting-api-openapi.yml
- filename: globaldatabase-com-verify-token-api-openapi.yml
  format: yaml
  label: Global Database Verify Token API
  slug: globaldatabase-com-verify-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-verify-token-api-openapi.yml
- filename: globaldatabase-com-well-known-api-openapi.yml
  format: yaml
  label: Global Database .well Known API
  slug: globaldatabase-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-well-known-api-openapi.yml
- filename: globaldatabase-com-osb-api-openapi.yml
  format: yaml
  label: Global Database Osb API
  slug: globaldatabase-com-osb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/globaldatabase-com/openapi/globaldatabase-com-osb-api-openapi.yml
authorization_urls: []
description: ''
docs: https://github.com/global-database/mcp-server#microsoft-copilot-studio
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Global Database Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: false
overview: 'No OAuth 2.0 scopes were found for Global Database, and nothing on record shows it using OAuth 2.0: no flow, authorization server or token endpoint appears in its published security definitions or documentation.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Global Database
provider_slug: globaldatabase-com
schemes: []
scope_count: 0
scope_names: []
scopes: []
slug: globaldatabase-com-scopes
source_filename: globaldatabase-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-09-19'\nmethod: probed\nsource: https://mcp.globaldatabase.com/.well-known/oauth-protected-resource + https://mcp.globaldatabase.com/.well-known/oauth-authorization-server + https://github.com/global-database/mcp-server (README, Copilot Studio section)\ndocs: https://github.com/global-database/mcp-server#microsoft-copilot-studio\nscope_count: 0\nsummary: >-\n  The provider runs an OAuth 2.1 authorization server for its MCP endpoint but publishes NO\n  scopes: the RFC 9728 protected-resource document declares `scopes_supported: []` and the\n  RFC 8414 document omits `scopes_supported` entirely. The README states it plainly (\"the\n  server publishes no scopes, and a non-empty one fails the token request\"). Authorization is\n  therefore all-or-nothing at the account level; entitlements (e.g. the AI-query entitlement\n  that returns 403 on POST /v2/ai/query) are enforced per account/module server-side, not via\n  OAuth scope. The consent page (\"You see exactly\
  \ what the assistant can read, and you can\n  revoke it later\" — landing page) is coarse-grained. The REST API uses a static token with no\n  scope concept; per-module permissions surface only through GET /v2/metrics\n  (permission / module / app blocks in the LimitError body).\nscopes: []\naccount_level_entitlements_observed_in_docs:\n- {name: AI-query entitlement, evidence: 'POST /v2/ai/query returns 403 {detail, code} \"No AI-query entitlement on the account\" (docs v2, Regis API errors table).'}\n- {name: module permissions, evidence: 'LimitError body carries access.permission / access.module / access.app and error_guard \"limits.daily\" (docs v2, Errors).'}\n"
source_yaml_url: https://artifacts.apis.io/globaldatabase-com/scopes/globaldatabase-com-scopes.yml
summary_line: no OAuth scopes found
tags:
- Company
- Company Data
- KYB
- Compliance
- Business Verification
- Beneficial Ownership
- Finance
- Credit Risk
- Data Enrichment
- Prospecting
- Webhook
- MCP
- AI Agents
- United Kingdom
token_bound: false
token_urls: []
---
