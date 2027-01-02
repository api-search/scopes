---
api_specs:
- filename: getleads-io-email-api-openapi.yml
  format: yaml
  label: GetLeads Email API
  slug: getleads-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-email-api-openapi.yml
- filename: getleads-io-enrich-api-openapi.yml
  format: yaml
  label: GetLeads Enrich API
  slug: getleads-io-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-enrich-api-openapi.yml
- filename: getleads-io-followers-api-openapi.yml
  format: yaml
  label: GetLeads Followers API
  slug: getleads-io-followers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-followers-api-openapi.yml
- filename: getleads-io-jobs-api-openapi.yml
  format: yaml
  label: GetLeads Jobs API
  slug: getleads-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-jobs-api-openapi.yml
- filename: getleads-io-lookup-api-openapi.yml
  format: yaml
  label: GetLeads Lookup API
  slug: getleads-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-lookup-api-openapi.yml
- filename: getleads-io-profile-monitoring-api-openapi.yml
  format: yaml
  label: GetLeads Profile Monitoring API
  slug: getleads-io-profile-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-profile-monitoring-api-openapi.yml
- filename: getleads-io-search-api-openapi.yml
  format: yaml
  label: GetLeads Search API
  slug: getleads-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-search-api-openapi.yml
- filename: getleads-io-signals-api-openapi.yml
  format: yaml
  label: GetLeads Signals API
  slug: getleads-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-signals-api-openapi.yml
- filename: getleads-io-social-engagement-api-openapi.yml
  format: yaml
  label: GetLeads Social Engagement API
  slug: getleads-io-social-engagement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-social-engagement-api-openapi.yml
- filename: getleads-io-usage-api-openapi.yml
  format: yaml
  label: GetLeads Usage API
  slug: getleads-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-usage-api-openapi.yml
- filename: getleads-io-zeroclick-api-openapi.yml
  format: yaml
  label: GetLeads Zeroclick API
  slug: getleads-io-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-zeroclick-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: GetLeads Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'GetLeads publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the GetLeads API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GetLeads
provider_slug: getleads-io
schemes: []
scope_count: 2
scope_names:
- mcp:tools
- offline_access
scopes:
- description: Access to the GetLeads MCP tools (scopes_supported in RFC 8414 / RFC 9728 metadata).
  flows: []
  scope: mcp:tools
- description: Refresh-token issuance.
  flows: []
  scope: offline_access
slug: getleads-io-scopes
source_filename: getleads-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://app.getleads.io/.well-known/oauth-authorization-server\n- https://app.getleads.io/.well-known/oauth-protected-resource\napplies_to: GetLeads MCP Server (https://app.getleads.io/api/mcp)\nscopes:\n- name: mcp:tools\n  description: Access to the GetLeads MCP tools (scopes_supported in RFC 8414 / RFC 9728 metadata).\n- name: offline_access\n  description: Refresh-token issuance.\n"
source_yaml_url: https://artifacts.apis.io/getleads-io/scopes/getleads-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- B2B Data
- Lead Generation
- Contact Data
- Data Enrichment
- Sales Intelligence
- MCP
- Agent-Native
- Email Verification
- Signals
token_bound: false
token_urls: []
---
