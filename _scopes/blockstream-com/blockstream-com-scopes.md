---
api_specs:
- filename: blockstream-com-openapi-generated.yml
  format: yaml
  label: Blockstream API
  slug: blockstream-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstream-com/openapi/_ae-authored/blockstream-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Blockstream Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Blockstream publishes 1 OAuth 2.0 scope via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Blockstream API on a user''s behalf.


  Tokens are issued from https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Blockstream
provider_slug: blockstream-com
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token
  name: OAuth2
  source: openapi/blockstream-com-openapi-generated.yml
scope_count: 1
scope_names:
- openid
scopes:
- description: ''
  flows:
  - clientCredentials
  scope: openid
slug: blockstream-com-scopes
source_filename: blockstream-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/blockstream-com-openapi-generated.yml\nschemes:\n- name: OAuth2\n  source: openapi/blockstream-com-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token\nscopes:\n- scope: openid\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/blockstream-com-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/blockstream-com/scopes/blockstream-com-scopes.yml
summary_line: 1 scope · clientCredentials
tags:
- Company
- Bitcoin
- Blockchain
- Infrastructure
- Wallets
token_bound: false
token_urls:
- https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token
---
