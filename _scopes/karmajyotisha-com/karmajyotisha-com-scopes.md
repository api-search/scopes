---
api_specs:
- filename: karmajyotisha-com-charts-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Charts API
  slug: karmajyotisha-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-charts-api-openapi.yml
- filename: karmajyotisha-com-jaimini-kp-and-special-points-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Jaimini, KP and special points API
  slug: karmajyotisha-com-jaimini-kp-and-special-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-jaimini-kp-and-special-points-api-openapi.yml
- filename: karmajyotisha-com-matching-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Matching API
  slug: karmajyotisha-com-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-matching-api-openapi.yml
- filename: karmajyotisha-com-panchang-and-muhurta-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Panchang and muhurta API
  slug: karmajyotisha-com-panchang-and-muhurta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-panchang-and-muhurta-api-openapi.yml
- filename: karmajyotisha-com-setup-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Setup API
  slug: karmajyotisha-com-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-setup-api-openapi.yml
- filename: karmajyotisha-com-strength-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Strength API
  slug: karmajyotisha-com-strength-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-strength-api-openapi.yml
- filename: karmajyotisha-com-timing-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Timing API
  slug: karmajyotisha-com-timing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-timing-api-openapi.yml
- filename: karmajyotisha-com-usage-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Usage API
  slug: karmajyotisha-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-usage-api-openapi.yml
- filename: karmajyotisha-com-yogas-and-doshas-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Yogas and doshas API
  slug: karmajyotisha-com-yogas-and-doshas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-yogas-and-doshas-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Karma Jyotisha Scopes
name_suffix: OAuth Scopes
note: OAuth is not declared in the REST OpenAPI (bearer API key only). It is used for MCP and ChatGPT sign-in; the authorization-server metadata (HTTP 200, application/json) lists one scope. No scopes reference page is published.
oauth_evidence: true
overview: 'Karma Jyotisha publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Karma Jyotisha API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Karma Jyotisha
provider_slug: karmajyotisha-com
schemes: []
scope_count: 1
scope_names:
- jyotisha
scopes:
- description: Only scope listed in scopes_supported; the docs say sign-in gives the chart tools (31 calculations, and in Claude the 4 reading tools too).
  flows: []
  scope: jyotisha
slug: karmajyotisha-com-scopes
source_filename: karmajyotisha-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://karmajyotisha.com/.well-known/oauth-authorization-server\nnote: OAuth is not declared in the REST OpenAPI (bearer API key only). It is used for MCP and ChatGPT sign-in; the authorization-server metadata (HTTP 200, application/json) lists one scope. No scopes reference page is published.\napplies_to: MCP server https://karmajyotisha.com/mcp (sign-in with email)\nscopes:\n- name: jyotisha\n  description: Only scope listed in scopes_supported; the docs say sign-in gives the chart tools (31 calculations, and in Claude the 4 reading tools too).\n"
source_yaml_url: https://artifacts.apis.io/karmajyotisha-com/scopes/karmajyotisha-com-scopes.yml
summary_line: 1 scope
tags:
- Company
- Astrology
- Vedic Astrology
- Kundli
- Panchang
- MCP
- REST API
- OpenAPI
token_bound: false
token_urls: []
---
