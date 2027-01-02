---
api_specs:
- filename: ezfol-io-analysis-api-openapi.yml
  format: yaml
  label: EZFol.io Analysis API
  slug: ezfol-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-analysis-api-openapi.yml
- filename: ezfol-io-chart-api-openapi.yml
  format: yaml
  label: EZFol.io Chart API
  slug: ezfol-io-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-chart-api-openapi.yml
- filename: ezfol-io-crypto-api-openapi.yml
  format: yaml
  label: EZFol.io Crypto API
  slug: ezfol-io-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-crypto-api-openapi.yml
- filename: ezfol-io-markets-api-openapi.yml
  format: yaml
  label: EZFol.io Markets API
  slug: ezfol-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-markets-api-openapi.yml
- filename: ezfol-io-portfolio-api-openapi.yml
  format: yaml
  label: EZFol.io Portfolio API
  slug: ezfol-io-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-portfolio-api-openapi.yml
- filename: ezfol-io-query-api-openapi.yml
  format: yaml
  label: EZFol.io Query API
  slug: ezfol-io-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-query-api-openapi.yml
- filename: ezfol-io-stock-api-openapi.yml
  format: yaml
  label: EZFol.io Stock API
  slug: ezfol-io-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-stock-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.ezfol.io/docs/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: EZFol.io Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'EZFol.io publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EZFol.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EZFol.io
provider_slug: ezfol-io
schemes: []
scope_count: 2
scope_names:
- portfolio:read
- portfolio:write
scopes:
- description: Read your portfolios, clients, holdings, settings, alerts and reports.
  flows: []
  scope: portfolio:read
- description: Create and change clients, portfolios, settings, alerts and reports, import transactions, and send invitations you ask for.
  flows: []
  scope: portfolio:write
slug: ezfol-io-scopes
source_filename: ezfol-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: EZFol.io OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.ezfol.io/docs/mcp/\ndocs: https://www.ezfol.io/docs/mcp/\ndiscovery:\n- https://api.ezfol.io/.well-known/oauth-protected-resource\n- https://api.ezfol.io/.well-known/oauth-authorization-server\napplies_to: EZFol.io MCP Connector (https://api.ezfol.io/mcp)\nscopes:\n- name: portfolio:read\n  description: Read your portfolios, clients, holdings, settings, alerts and reports.\n- name: portfolio:write\n  description: Create and change clients, portfolios, settings, alerts and reports, import transactions, and send invitations you ask for.\n"
source_yaml_url: https://artifacts.apis.io/ezfol-io/scopes/ezfol-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Financial Advisors
- Portfolio Management
- Wealth Management
- Investment Analytics
- Market Data
- MCP
- Reporting
token_bound: false
token_urls: []
---
