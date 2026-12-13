---
authorization_urls:
- https://cheese.example.com/oauth/authorize
description: ''
docs: ''
flows:
- implicit
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Sourcey Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Sourcey publishes 4 OAuth 2.0 scopes via the implicit and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sourcey API on a user''s behalf.


  Tokens are issued from https://cheese.example.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sourcey
provider_slug: sourcey-com
schemes:
- description: OAuth2 authentication for full API access
  flows:
  - authorizationUrl: https://cheese.example.com/oauth/authorize
    flow: implicit
  - authorizationUrl: https://cheese.example.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://cheese.example.com/oauth/token
  name: cheesy_oauth
  source: openapi/sourcey-com-openapi.json
scope_count: 4
scope_names:
- read:cheeses
- read:orders
- write:cheeses
- write:orders
scopes:
- description: Read cheese data
  flows:
  - authorizationCode
  - implicit
  scope: read:cheeses
- description: View order history
  flows:
  - authorizationCode
  - implicit
  scope: read:orders
- description: Create and update cheeses
  flows:
  - authorizationCode
  - implicit
  scope: write:cheeses
- description: Place and manage orders
  flows:
  - authorizationCode
  - implicit
  scope: write:orders
slug: sourcey-com-scopes
source_filename: sourcey-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/sourcey-com-openapi.json\nschemes:\n- name: cheesy_oauth\n  source: openapi/sourcey-com-openapi.json\n  flows:\n  - flow: implicit\n    authorizationUrl: https://cheese.example.com/oauth/authorize\n  - flow: authorizationCode\n    authorizationUrl: https://cheese.example.com/oauth/authorize\n    tokenUrl: https://cheese.example.com/oauth/token\n  description: OAuth2 authentication for full API access\nscopes:\n- scope: read:cheeses\n  description: Read cheese data\n  flows:\n  - authorizationCode\n  - implicit\n  sources:\n  - openapi/sourcey-com-openapi.json\n- scope: read:orders\n  description: View order history\n  flows:\n  - authorizationCode\n  - implicit\n  sources:\n  - openapi/sourcey-com-openapi.json\n- scope: write:cheeses\n  description: Create and update cheeses\n  flows:\n  - authorizationCode\n  - implicit\n  sources:\n  - openapi/sourcey-com-openapi.json\n- scope: write:orders\n  description: Place and\
  \ manage orders\n  flows:\n  - authorizationCode\n  - implicit\n  sources:\n  - openapi/sourcey-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sourcey-com/scopes/sourcey-com-scopes.yml
summary_line: 4 scopes · implicit/authorizationCode
tags:
- Documentation
- Open Source
- Developer Tools
- Software Engineering
- API Management
token_bound: false
token_urls:
- https://cheese.example.com/oauth/token
---
