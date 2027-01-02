---
api_specs:
- filename: finalclose-io-funds-api-openapi.yml
  format: yaml
  label: Final Close Funds API
  slug: finalclose-io-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finalclose-io/openapi/finalclose-io-funds-api-openapi.yml
- filename: finalclose-io-lps-api-openapi.yml
  format: yaml
  label: Final Close Lps API
  slug: finalclose-io-lps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finalclose-io/openapi/finalclose-io-lps-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.finalclose.io/docs#connect
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Final Close Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Final Close publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Final Close API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Final Close
provider_slug: finalclose-io
schemes: []
scope_count: 6
scope_names:
- lps:read
- pipeline:write
- openid
- profile
- email
- offline_access
scopes:
- description: search, profiles and warm paths
  flows: []
  scope: lps:read
- description: pipeline and lists
  flows: []
  scope: pipeline:write
- description: OpenID Connect sign-in (listed in scopes_supported)
  flows: []
  scope: openid
- description: Profile claims (listed in scopes_supported)
  flows: []
  scope: profile
- description: Email claims (listed in scopes_supported)
  flows: []
  scope: email
- description: Refresh tokens (listed in scopes_supported)
  flows: []
  scope: offline_access
slug: finalclose-io-scopes
source_filename: finalclose-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.finalclose.io/.well-known/oauth-protected-resource\n- https://www.finalclose.io/docs.md\ndocs: https://www.finalclose.io/docs#connect\napplies_to: MCP server (OAuth 2.1); the REST API uses API keys without scopes\nscopes:\n- name: lps:read\n  description: search, profiles and warm paths\n- name: pipeline:write\n  description: pipeline and lists\n- name: openid\n  description: OpenID Connect sign-in (listed in scopes_supported)\n- name: profile\n  description: Profile claims (listed in scopes_supported)\n- name: email\n  description: Email claims (listed in scopes_supported)\n- name: offline_access\n  description: Refresh tokens (listed in scopes_supported)\n"
source_yaml_url: https://artifacts.apis.io/finalclose-io/scopes/finalclose-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Venture Capital
- Limited Partners
- Fundraising
- Private Equity
- Investor Data
- MCP
token_bound: false
token_urls: []
---
