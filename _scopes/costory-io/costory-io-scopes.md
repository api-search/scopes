---
api_specs:
- filename: costory-io-access-api-openapi.yml
  format: yaml
  label: Costory Access API
  slug: costory-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-access-api-openapi.yml
- filename: costory-io-admin-api-openapi.yml
  format: yaml
  label: Costory Admin API
  slug: costory-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-admin-api-openapi.yml
- filename: costory-io-admin-billing-datasources-api-openapi.yml
  format: yaml
  label: Costory Admin Billing Datasources API
  slug: costory-io-admin-billing-datasources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-admin-billing-datasources-api-openapi.yml
- filename: costory-io-admin-teams-api-openapi.yml
  format: yaml
  label: Costory Admin Teams API
  slug: costory-io-admin-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-admin-teams-api-openapi.yml
- filename: costory-io-alerts-v2-api-openapi.yml
  format: yaml
  label: Costory Alerts V2 API
  slug: costory-io-alerts-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-alerts-v2-api-openapi.yml
- filename: costory-io-budgets-api-openapi.yml
  format: yaml
  label: Costory Budgets API
  slug: costory-io-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-budgets-api-openapi.yml
- filename: costory-io-custom-metrics-api-openapi.yml
  format: yaml
  label: Costory Custom Metrics API
  slug: costory-io-custom-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-custom-metrics-api-openapi.yml
- filename: costory-io-dashboards-api-openapi.yml
  format: yaml
  label: Costory Dashboards API
  slug: costory-io-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-dashboards-api-openapi.yml
- filename: costory-io-dimensions-api-openapi.yml
  format: yaml
  label: Costory Dimensions API
  slug: costory-io-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-dimensions-api-openapi.yml
- filename: costory-io-enrichments-api-openapi.yml
  format: yaml
  label: Costory Enrichments API
  slug: costory-io-enrichments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-enrichments-api-openapi.yml
- filename: costory-io-events-api-openapi.yml
  format: yaml
  label: Costory Events API
  slug: costory-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-events-api-openapi.yml
- filename: costory-io-metrics-api-openapi.yml
  format: yaml
  label: Costory Metrics API
  slug: costory-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-metrics-api-openapi.yml
- filename: costory-io-query-costs-api-openapi.yml
  format: yaml
  label: Costory Query Costs API
  slug: costory-io-query-costs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-query-costs-api-openapi.yml
- filename: costory-io-reports-api-openapi.yml
  format: yaml
  label: Costory Reports API
  slug: costory-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costory-io/openapi/costory-io-reports-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Costory Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Costory publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Costory API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Costory
provider_slug: costory-io
schemes: []
scope_count: 2
scope_names:
- email
- profile
scopes:
- description: Listed in scopes_supported of the MCP protected-resource metadata.
  flows: []
  scope: email
- description: Listed in scopes_supported of the MCP protected-resource metadata.
  flows: []
  scope: profile
slug: costory-io-scopes
source_filename: costory-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://app-api.costory.io/.well-known/oauth-protected-resource/mcp\napplies_to: Costory FinOps MCP (OAuth via Clerk); the REST API uses bearer API tokens, not OAuth scopes.\nauthorization_server: https://clerk.costory.io\nscopes:\n- name: email\n  description: Listed in scopes_supported of the MCP protected-resource metadata.\n- name: profile\n  description: Listed in scopes_supported of the MCP protected-resource metadata.\n"
source_yaml_url: https://artifacts.apis.io/costory-io/scopes/costory-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- FinOps
- Cloud Cost Management
- Cost Allocation
- MCP
- Budgets
- Alerts
- Kubernetes
- LLM Cost
token_bound: false
token_urls: []
---
