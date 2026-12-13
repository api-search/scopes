---
api_specs:
- filename: taxmeter-lt-agent-api-openapi.yml
  format: yaml
  label: Taxmeter Agent API
  slug: taxmeter-lt-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxmeter-lt/openapi/taxmeter-lt-agent-api-openapi.yml
- filename: taxmeter-lt-upload-api-openapi.yml
  format: yaml
  label: Taxmeter Upload API
  slug: taxmeter-lt-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taxmeter-lt/openapi/taxmeter-lt-upload-api-openapi.yml
authorization_urls:
- https://app.taxmeter.lt/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Taxmeter Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Taxmeter publishes 7 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Taxmeter API on a user''s behalf.


  Tokens are issued from https://app.taxmeter.lt/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Taxmeter
provider_slug: taxmeter-lt
schemes:
- description: Public client authorization code with mandatory S256 PKCE; resource=https://app.taxmeter.lt/mcp. Discover registration and issuer at https://app.taxmeter.lt/.well-known/oauth-authorization-server
  flows:
  - authorizationUrl: https://app.taxmeter.lt/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://app.taxmeter.lt/oauth/token
  name: oauth
  source: openapi/taxmeter-lt-openapi.json
scope_count: 7
scope_names:
- approve
- configure
- export
- prepare
- read
- review
- revise
scopes:
- description: approve
  flows:
  - authorizationCode
  scope: approve
- description: configure
  flows:
  - authorizationCode
  scope: configure
- description: export
  flows:
  - authorizationCode
  scope: export
- description: prepare
  flows:
  - authorizationCode
  scope: prepare
- description: read
  flows:
  - authorizationCode
  scope: read
- description: review
  flows:
  - authorizationCode
  scope: review
- description: revise
  flows:
  - authorizationCode
  scope: revise
slug: taxmeter-lt-scopes
source_filename: taxmeter-lt-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/taxmeter-lt-openapi.json\nschemes:\n- name: oauth\n  source: openapi/taxmeter-lt-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.taxmeter.lt/oauth/authorize\n    tokenUrl: https://app.taxmeter.lt/oauth/token\n  description: Public client authorization code with mandatory S256 PKCE; resource=https://app.taxmeter.lt/mcp.\n    Discover registration and issuer at https://app.taxmeter.lt/.well-known/oauth-authorization-server\nscopes:\n- scope: approve\n  description: approve\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/taxmeter-lt-openapi.json\n- scope: configure\n  description: configure\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/taxmeter-lt-openapi.json\n- scope: export\n  description: export\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/taxmeter-lt-openapi.json\n- scope: prepare\n  description: prepare\n  flows:\n  - authorizationCode\n  sources:\n\
  \  - openapi/taxmeter-lt-openapi.json\n- scope: read\n  description: read\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/taxmeter-lt-openapi.json\n- scope: review\n  description: review\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/taxmeter-lt-openapi.json\n- scope: revise\n  description: revise\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/taxmeter-lt-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/taxmeter-lt/scopes/taxmeter-lt-scopes.yml
summary_line: 7 scopes · authorizationCode
tags:
- Accounting
- Artificial Intelligence
- Bookkeeping
- VAT
- Lithuania
token_bound: false
token_urls:
- https://app.taxmeter.lt/oauth/token
---
