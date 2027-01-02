---
api_specs:
- filename: penelope-health-health-checks-api-openapi.yml
  format: yaml
  label: Penelope Health Health checks API
  slug: penelope-health-health-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-health-checks-api-openapi.yml
- filename: penelope-health-insurance-plans-api-openapi.yml
  format: yaml
  label: Penelope Health Insurance plans API
  slug: penelope-health-insurance-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-insurance-plans-api-openapi.yml
- filename: penelope-health-policies-api-openapi.yml
  format: yaml
  label: Penelope Health Policies API
  slug: penelope-health-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penelope-health/openapi/penelope-health-policies-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Penelope Health Scopes
name_suffix: OAuth Scopes
note: Scopes are the scopes_supported values of the served protected-resource and authorization-server metadata; descriptions are the standard OIDC meanings, not provider text. No product-level permission scopes are published.
oauth_evidence: true
overview: 'Penelope Health publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Penelope Health API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Penelope Health
provider_slug: penelope-health
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email address claim
  flows: []
  scope: email
- description: Refresh token issuance
  flows: []
  scope: offline_access
slug: penelope-health-scopes
source_filename: penelope-health-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://api.penelope.health/.well-known/oauth-protected-resource/mcp\nname: Penelope Health OAuth scopes\napplies_to: MCP server (https://api.penelope.health/mcp); the REST API uses x-api-key only\nauthorization_server: https://auth.penelope.health\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile claims\n- name: email\n  description: Email address claim\n- name: offline_access\n  description: Refresh token issuance\nnote: Scopes are the scopes_supported values of the served protected-resource and authorization-server metadata; descriptions are the standard OIDC meanings, not provider text. No product-level permission scopes are published.\n"
source_yaml_url: https://artifacts.apis.io/penelope-health/scopes/penelope-health-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Healthcare
- Health Insurance
- Payer Policies
- Prior Authorization
- Medical Coverage
- Revenue Cycle Management
- MCP
token_bound: false
token_urls: []
---
