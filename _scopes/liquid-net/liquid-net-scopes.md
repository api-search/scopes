---
api_specs:
- filename: liquid-net-openapi-generated.yml
  format: yaml
  label: Liquid Network API
  slug: liquid-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-net/openapi/_ae-authored/liquid-net-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Liquid Network Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Liquid Network publishes 3 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Liquid Network API on a user''s behalf.


  Tokens are issued from https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Liquid Network
provider_slug: liquid-net
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token
  name: OAuth2_Client_Credentials
  source: openapi/liquid-net-openapi-generated.yml
scope_count: 3
scope_names:
- email
- openid
- token-portal
scopes:
- description: ''
  flows:
  - clientCredentials
  scope: email
- description: ''
  flows:
  - clientCredentials
  scope: openid
- description: ''
  flows:
  - clientCredentials
  scope: token-portal
slug: liquid-net-scopes
source_filename: liquid-net-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: derived\nsource: openapi/liquid-net-openapi-generated.yml\nschemes:\n- name: OAuth2_Client_Credentials\n  source: openapi/liquid-net-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token\nscopes:\n- scope: email\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/liquid-net-openapi-generated.yml\n- scope: openid\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/liquid-net-openapi-generated.yml\n- scope: token-portal\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/liquid-net-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/liquid-net/scopes/liquid-net-scopes.yml
summary_line: 3 scopes · clientCredentials
tags:
- Bitcoin
- Capital Markets
- Infrastructure
- Developers
- Merchants
token_bound: false
token_urls:
- https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token
---
