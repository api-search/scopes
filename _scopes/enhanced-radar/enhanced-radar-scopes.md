---
api_specs:
- filename: enhanced-radar-openapi-generated.yml
  format: yaml
  label: Enhanced Radar API
  slug: enhanced-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/enhanced-radar/openapi/_ae-authored/enhanced-radar-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://enhancedradar.com/docs/api/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Enhanced Radar Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Enhanced Radar publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Enhanced Radar API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Enhanced Radar
provider_slug: enhanced-radar
schemes: []
scope_count: 6
scope_names:
- api:read
- api:onboarding
- email
- offline_access
- openid
- profile
scopes:
- description: Required by every route except GET /health (public), GET /api/v0/facilities/search and GET /api/v0/pricing.
  flows: []
  scope: api:read
- description: Accepted by GET /api/v0/facilities/search and GET /api/v0/pricing.
  flows: []
  scope: api:onboarding
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
slug: enhanced-radar-scopes
source_filename: enhanced-radar-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: searched\nsource: https://enhancedradar.com/docs/api/authentication\ndocs: https://enhancedradar.com/docs/api/authentication\nscopes:\n- name: api:read\n  description: Required by every route except GET /health (public), GET /api/v0/facilities/search and GET /api/v0/pricing.\n  kind: api-key-permission\n- name: api:onboarding\n  description: Accepted by GET /api/v0/facilities/search and GET /api/v0/pricing.\n  kind: api-key-permission\n- name: email\n  kind: oauth\n  source: https://api.enhancedradar.com/.well-known/oauth-authorization-server\n- name: offline_access\n  kind: oauth\n  source: https://api.enhancedradar.com/.well-known/oauth-authorization-server\n- name: openid\n  kind: oauth\n  source: https://api.enhancedradar.com/.well-known/oauth-authorization-server\n- name: profile\n  kind: oauth\n  source: https://api.enhancedradar.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/enhanced-radar/scopes/enhanced-radar-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Aviation
- Artificial Intelligence
- Air Traffic Control
- Aviation Safety
- Machine Learning
- Datasets
- Transportation
token_bound: false
token_urls: []
---
