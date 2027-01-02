---
api_specs:
- filename: vooks-bulk-api-openapi.yml
  format: yaml
  label: Vooks Bulk API
  slug: vooks-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-bulk-api-openapi.yml
- filename: vooks-catalog-api-openapi.yml
  format: yaml
  label: Vooks Catalog API
  slug: vooks-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-catalog-api-openapi.yml
- filename: vooks-pricing-api-openapi.yml
  format: yaml
  label: Vooks Pricing API
  slug: vooks-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-pricing-api-openapi.yml
- filename: vooks-sandbox-api-openapi.yml
  format: yaml
  label: Vooks Sandbox API
  slug: vooks-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vooks/openapi/vooks-sandbox-api-openapi.yml
authorization_urls:
- https://www.vooks.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Vooks Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Vooks publishes 3 OAuth 2.0 scopes via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Vooks API on a user''s behalf.


  Tokens are issued from https://www.vooks.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Vooks
provider_slug: vooks
schemes:
- description: 'OAuth 2.0 against the Vooks authorization server. Reads need no token; a token raises the rate limit from 600 to 3,000 requests a minute and is required for catalog exports. Metadata: https://www.vooks.com/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://www.vooks.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://www.vooks.com/oauth/token
  - flow: clientCredentials
    tokenUrl: https://www.vooks.com/oauth/token
  name: vooksOAuth
  source: openapi/vooks-openapi.json
scope_count: 3
scope_names:
- catalog:export
- catalog:read
- pricing:read
scopes:
- description: Start and download bulk catalog exports. The only scope that writes anything.
  flows:
  - authorizationCode
  - clientCredentials
  scope: catalog:export
- description: 'Read the published catalog: search titles, fetch one title, list topics.'
  flows:
  - authorizationCode
  - clientCredentials
  scope: catalog:read
- description: Read the published subscription plans, their prices and the trial terms.
  flows:
  - authorizationCode
  - clientCredentials
  scope: pricing:read
slug: vooks-scopes
source_filename: vooks-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/vooks-openapi.json\nschemes:\n- name: vooksOAuth\n  source: openapi/vooks-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.vooks.com/oauth/authorize\n    tokenUrl: https://www.vooks.com/oauth/token\n  - flow: clientCredentials\n    tokenUrl: https://www.vooks.com/oauth/token\n  description: 'OAuth 2.0 against the Vooks authorization server. Reads need no token; a token\n    raises the rate limit from 600 to 3,000 requests a minute and is required for catalog exports.\n    Metadata: https://www.vooks.com/.well-known/oauth-authorization-server'\nscopes:\n- scope: catalog:export\n  description: Start and download bulk catalog exports. The only scope that writes anything.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/vooks-openapi.json\n- scope: catalog:read\n  description: 'Read the published catalog: search titles, fetch one title, list topics.'\n\
  \  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/vooks-openapi.json\n- scope: pricing:read\n  description: Read the published subscription plans, their prices and the trial terms.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/vooks-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vooks/scopes/vooks-scopes.yml
summary_line: 3 scopes · authorizationCode/clientCredentials
tags:
- Company
token_bound: false
token_urls:
- https://www.vooks.com/oauth/token
---
