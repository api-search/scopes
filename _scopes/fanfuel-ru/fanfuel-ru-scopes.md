---
api_specs:
- filename: fanfuel-ru-agents-api-openapi.yml
  format: yaml
  label: FanFuel Agents API
  slug: fanfuel-ru-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fanfuel-ru/openapi/fanfuel-ru-agents-api-openapi.yml
authorization_urls:
- https://fanfuel.ru/settings/agents
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: FanFuel Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'FanFuel publishes 8 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the FanFuel API on a user''s behalf.


  Tokens are issued from https://fanfuel.ru/api/v1/agents/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FanFuel
provider_slug: fanfuel-ru
schemes:
- flows:
  - authorizationUrl: https://fanfuel.ru/settings/agents
    flow: authorizationCode
    tokenUrl: https://fanfuel.ru/api/v1/agents/oauth/token
  name: oauth
  source: openapi/fanfuel-ru-openapi.json
scope_count: 8
scope_names:
- alerts
- messages
- orders
- posts
- products
- publish
- reply
- store
scopes:
- description: alerts
  flows:
  - authorizationCode
  scope: alerts
- description: messages
  flows:
  - authorizationCode
  scope: messages
- description: orders
  flows:
  - authorizationCode
  scope: orders
- description: posts
  flows:
  - authorizationCode
  scope: posts
- description: products
  flows:
  - authorizationCode
  scope: products
- description: publish
  flows:
  - authorizationCode
  scope: publish
- description: reply
  flows:
  - authorizationCode
  scope: reply
- description: store
  flows:
  - authorizationCode
  scope: store
slug: fanfuel-ru-scopes
source_filename: fanfuel-ru-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: derived\nsource: openapi/fanfuel-ru-openapi.json\nschemes:\n- name: oauth\n  source: openapi/fanfuel-ru-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://fanfuel.ru/settings/agents\n    tokenUrl: https://fanfuel.ru/api/v1/agents/oauth/token\nscopes:\n- scope: alerts\n  description: alerts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/fanfuel-ru-openapi.json\n- scope: messages\n  description: messages\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/fanfuel-ru-openapi.json\n- scope: orders\n  description: orders\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/fanfuel-ru-openapi.json\n- scope: posts\n  description: posts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/fanfuel-ru-openapi.json\n- scope: products\n  description: products\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/fanfuel-ru-openapi.json\n- scope: publish\n  description: publish\n  flows:\n  -\
  \ authorizationCode\n  sources:\n  - openapi/fanfuel-ru-openapi.json\n- scope: reply\n  description: reply\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/fanfuel-ru-openapi.json\n- scope: store\n  description: store\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/fanfuel-ru-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/fanfuel-ru/scopes/fanfuel-ru-scopes.yml
summary_line: 8 scopes · authorizationCode
tags:
- Company
- DigitalGoods
- Marketplace
- AI
- Russian
token_bound: false
token_urls:
- https://fanfuel.ru/api/v1/agents/oauth/token
---
