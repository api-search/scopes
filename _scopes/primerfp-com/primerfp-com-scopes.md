---
api_specs:
- filename: primerfp-com-openapi-generated.yml
  format: yaml
  label: PrimeRFP API
  slug: primerfp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primerfp-com/openapi/_ae-authored/primerfp-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: PrimeRFP Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'PrimeRFP publishes 1 OAuth 2.0 scope via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the PrimeRFP API on a user''s behalf.


  Tokens are issued from https://mcp.primerfp.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PrimeRFP
provider_slug: primerfp-com
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://mcp.primerfp.com/oauth/token
  name: OAuth_2.0_Client_Credentials
  source: openapi/primerfp-com-openapi-generated.yml
scope_count: 1
scope_names:
- mcp
scopes:
- description: ''
  flows:
  - clientCredentials
  scope: mcp
slug: primerfp-com-scopes
source_filename: primerfp-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/primerfp-com-openapi-generated.yml\nschemes:\n- name: OAuth_2.0_Client_Credentials\n  source: openapi/primerfp-com-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://mcp.primerfp.com/oauth/token\nscopes:\n- scope: mcp\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/primerfp-com-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/primerfp-com/scopes/primerfp-com-scopes.yml
summary_line: 1 scope · clientCredentials
tags:
- Federal
- Intelligence
- Market Research
- Software-as-a-Service
- Analytics
token_bound: false
token_urls:
- https://mcp.primerfp.com/oauth/token
---
