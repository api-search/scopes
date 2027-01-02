---
api_specs:
- filename: kifly-io-openapi-generated.yml
  format: yaml
  label: Kifly — Agentic Commerce & Payments API
  slug: kifly-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kifly-io/openapi/_ae-authored/kifly-io-openapi-generated.yml
authorization_urls:
- https://kifly.ai/.well-known/oauth-authorization-server
description: ''
docs: ''
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Kifly — Agentic Commerce & Payments Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Kifly — Agentic Commerce & Payments publishes 1 OAuth 2.0 scope via the clientCredentials and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kifly — Agentic Commerce & Payments API on a user''s behalf.


  Tokens are issued from https://kifly.ai/.well-known/oauth-authorization-server.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kifly — Agentic Commerce & Payments
provider_slug: kifly-io
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://kifly.ai/.well-known/oauth-authorization-server
  - authorizationUrl: https://kifly.ai/.well-known/oauth-authorization-server
    flow: authorizationCode
    tokenUrl: https://kifly.ai/.well-known/oauth-authorization-server
  name: OAuth_2.1
  source: openapi/kifly-io-openapi-generated.yml
scope_count: 1
scope_names:
- buyer:write
scopes:
- description: ''
  flows:
  - authorizationCode
  - clientCredentials
  scope: buyer:write
slug: kifly-io-scopes
source_filename: kifly-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/kifly-io-openapi-generated.yml\nschemes:\n- name: OAuth_2.1\n  source: openapi/kifly-io-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://kifly.ai/.well-known/oauth-authorization-server\n  - flow: authorizationCode\n    authorizationUrl: https://kifly.ai/.well-known/oauth-authorization-server\n    tokenUrl: https://kifly.ai/.well-known/oauth-authorization-server\nscopes:\n- scope: buyer:write\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/kifly-io-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/kifly-io/scopes/kifly-io-scopes.yml
summary_line: 1 scope · clientCredentials/authorizationCode
tags:
- Payments
- AI Checkout
- E‑commerce Integration
- Merchant Tools
token_bound: false
token_urls:
- https://kifly.ai/.well-known/oauth-authorization-server
---
