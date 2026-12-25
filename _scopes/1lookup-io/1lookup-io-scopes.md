---
api_specs:
- filename: 1lookup-io-account-api-openapi.yml
  format: yaml
  label: 1Lookup Account API
  slug: 1lookup-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-account-api-openapi.yml
- filename: 1lookup-io-bulk-api-openapi.yml
  format: yaml
  label: 1Lookup Bulk API
  slug: 1lookup-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-bulk-api-openapi.yml
- filename: 1lookup-io-business-api-openapi.yml
  format: yaml
  label: 1Lookup Business API
  slug: 1lookup-io-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-business-api-openapi.yml
- filename: 1lookup-io-content-api-openapi.yml
  format: yaml
  label: 1Lookup Content API
  slug: 1lookup-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-content-api-openapi.yml
- filename: 1lookup-io-email-api-openapi.yml
  format: yaml
  label: 1Lookup Email API
  slug: 1lookup-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-email-api-openapi.yml
- filename: 1lookup-io-enrichment-api-openapi.yml
  format: yaml
  label: 1Lookup Enrichment API
  slug: 1lookup-io-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-enrichment-api-openapi.yml
- filename: 1lookup-io-ip-api-openapi.yml
  format: yaml
  label: 1Lookup IP API
  slug: 1lookup-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-ip-api-openapi.yml
- filename: 1lookup-io-monitoring-api-openapi.yml
  format: yaml
  label: 1Lookup Monitoring API
  slug: 1lookup-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-monitoring-api-openapi.yml
- filename: 1lookup-io-phone-api-openapi.yml
  format: yaml
  label: 1Lookup Phone API
  slug: 1lookup-io-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-phone-api-openapi.yml
- filename: 1lookup-io-seo-api-openapi.yml
  format: yaml
  label: 1Lookup SEO API
  slug: 1lookup-io-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-seo-api-openapi.yml
- filename: 1lookup-io-social-api-openapi.yml
  format: yaml
  label: 1Lookup Social API
  slug: 1lookup-io-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-social-api-openapi.yml
- filename: 1lookup-io-web-api-openapi.yml
  format: yaml
  label: 1Lookup Web API
  slug: 1lookup-io-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-web-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.1lookup.io/mcp/oauth
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: 1Lookup Scopes
name_suffix: OAuth Scopes
note: The REST OpenAPI declares only bearer API-key auth; OAuth 2.1 is documented for the hosted MCP server only.
oauth_evidence: true
overview: '1Lookup publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the 1Lookup API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: 1Lookup
provider_slug: 1lookup-io
schemes: []
scope_count: 1
scope_names:
- lookup
scopes:
- description: The single scope the MCP authorization server publishes; it grants the five MCP tools (validate_phone, verify_email, ip_lookup, bulk_verify, get_account). A token without it is rejected at the API boundary and at the endpoint.
  flows: []
  scope: lookup
slug: 1lookup-io-scopes
source_filename: 1lookup-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.1lookup.io/mcp/oauth\ndocs: https://www.1lookup.io/mcp/oauth\nnote: The REST OpenAPI declares only bearer API-key auth; OAuth 2.1 is documented for the hosted MCP server only.\nscopes:\n- name: lookup\n  description: The single scope the MCP authorization server publishes; it grants the five MCP tools (validate_phone, verify_email, ip_lookup, bulk_verify, get_account). A token without it is rejected at the API boundary and at the endpoint.\n  surface: https://app.1lookup.io/api/mcp\n"
source_yaml_url: https://artifacts.apis.io/1lookup-io/scopes/1lookup-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Phone Validation
- Email Verification
- IP Geolocation
- Data Enrichment
- HLR Lookup
- Fraud Prevention
- MCP
token_bound: false
token_urls: []
---
