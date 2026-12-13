---
api_specs:
- filename: url2md-io-authorize-api-openapi.yml
  format: yaml
  label: url2md Authorize API
  slug: url2md-io-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-authorize-api-openapi.yml
- filename: url2md-io-favicon-svg-api-openapi.yml
  format: yaml
  label: url2md Favicon.svg API
  slug: url2md-io-favicon-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-favicon-svg-api-openapi.yml
- filename: url2md-io-health-api-openapi.yml
  format: yaml
  label: url2md Health API
  slug: url2md-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-health-api-openapi.yml
- filename: url2md-io-icon-png-api-openapi.yml
  format: yaml
  label: url2md Icon.png API
  slug: url2md-io-icon-png-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-icon-png-api-openapi.yml
- filename: url2md-io-icon-svg-api-openapi.yml
  format: yaml
  label: url2md Icon.svg API
  slug: url2md-io-icon-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-icon-svg-api-openapi.yml
- filename: url2md-io-llms-txt-api-openapi.yml
  format: yaml
  label: url2md Llms.txt API
  slug: url2md-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-llms-txt-api-openapi.yml
- filename: url2md-io-mcp-api-openapi.yml
  format: yaml
  label: url2md MCP API
  slug: url2md-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-mcp-api-openapi.yml
- filename: url2md-io-md-api-openapi.yml
  format: yaml
  label: url2md Md API
  slug: url2md-io-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-md-api-openapi.yml
- filename: url2md-io-oauth-api-openapi.yml
  format: yaml
  label: url2md OAuth API
  slug: url2md-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-oauth-api-openapi.yml
- filename: url2md-io-og-png-api-openapi.yml
  format: yaml
  label: url2md Og.png API
  slug: url2md-io-og-png-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-og-png-api-openapi.yml
- filename: url2md-io-openapi-json-api-openapi.yml
  format: yaml
  label: url2md Openapi.json API
  slug: url2md-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-openapi-json-api-openapi.yml
- filename: url2md-io-privacy-api-openapi.yml
  format: yaml
  label: url2md Privacy API
  slug: url2md-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-privacy-api-openapi.yml
- filename: url2md-io-register-api-openapi.yml
  format: yaml
  label: url2md Register API
  slug: url2md-io-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-register-api-openapi.yml
- filename: url2md-io-stats-api-openapi.yml
  format: yaml
  label: url2md Stats API
  slug: url2md-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-stats-api-openapi.yml
- filename: url2md-io-token-api-openapi.yml
  format: yaml
  label: url2md Token API
  slug: url2md-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-token-api-openapi.yml
- filename: url2md-io-url2md-api-openapi.yml
  format: yaml
  label: url2md Url2md API
  slug: url2md-io-url2md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-url2md-api-openapi.yml
- filename: url2md-io-well-known-api-openapi.yml
  format: yaml
  label: url2md .well Known API
  slug: url2md-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/url2md-io/openapi/url2md-io-well-known-api-openapi.yml
authorization_urls:
- https://url2md.io/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: url2md Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'url2md publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the url2md API on a user''s behalf.


  Tokens are issued from https://url2md.io/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: url2md
provider_slug: url2md-io
schemes:
- description: 'OAuth 2.1 for the hosted MCP connector only. Discovery: /.well-known/oauth-authorization-server and /.well-known/oauth-protected-resource/mcp. Clients register at /register or carry a Client ID Metadata Document; PKCE S256 is required of every client; the user signs in with GitHub on the consent page. No paid route uses it: x402 is the only paid-access mechanism.'
  flows:
  - authorizationUrl: https://url2md.io/authorize
    flow: authorizationCode
    tokenUrl: https://url2md.io/token
  name: mcpOAuth
  source: openapi/url2md-io-openapi.json
scope_count: 1
scope_names:
- url2md:fetch
scopes:
- description: Call the connector's one tool, fetch_markdown, within the signed-in user's allowance
  flows:
  - authorizationCode
  scope: url2md:fetch
slug: url2md-io-scopes
source_filename: url2md-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/url2md-io-openapi.json\nschemes:\n- name: mcpOAuth\n  source: openapi/url2md-io-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://url2md.io/authorize\n    tokenUrl: https://url2md.io/token\n  description: 'OAuth 2.1 for the hosted MCP connector only. Discovery: /.well-known/oauth-authorization-server\n    and /.well-known/oauth-protected-resource/mcp. Clients register at /register or carry a\n    Client ID Metadata Document; PKCE S256 is required of every client; the user signs in with\n    GitHub on the consent page. No paid route uses it: x402 is the only paid-access mechanism.'\nscopes:\n- scope: url2md:fetch\n  description: Call the connector's one tool, fetch_markdown, within the signed-in user's allowance\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/url2md-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/url2md-io/scopes/url2md-io-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Markdown
- Conversion
- Web
token_bound: false
token_urls:
- https://url2md.io/token
---
