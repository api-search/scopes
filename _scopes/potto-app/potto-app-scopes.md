---
api_specs:
- filename: potto-app-journeys-api-openapi.yml
  format: yaml
  label: Potto Journeys API
  slug: potto-app-journeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-journeys-api-openapi.yml
- filename: potto-app-learnables-api-openapi.yml
  format: yaml
  label: Potto Learnables API
  slug: potto-app-learnables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-learnables-api-openapi.yml
- filename: potto-app-learning-api-openapi.yml
  format: yaml
  label: Potto Learning API
  slug: potto-app-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-learning-api-openapi.yml
- filename: potto-app-lessons-api-openapi.yml
  format: yaml
  label: Potto Lessons API
  slug: potto-app-lessons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-lessons-api-openapi.yml
- filename: potto-app-potto-japan-agent-api-api-openapi.yml
  format: yaml
  label: Potto Potto Japan Agent API
  slug: potto-app-potto-japan-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-potto-japan-agent-api-api-openapi.yml
- filename: potto-app-worlds-api-openapi.yml
  format: yaml
  label: Potto Worlds API
  slug: potto-app-worlds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potto-app/openapi/potto-app-worlds-api-openapi.yml
authorization_urls:
- https://potto.app/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Potto Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Potto publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Potto API on a user''s behalf.


  Tokens are issued from https://potto.app/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Potto
provider_slug: potto-app
schemes:
- flows:
  - authorizationUrl: https://potto.app/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://potto.app/oauth/token
  name: pottoOAuth
  source: openapi/potto-app-openapi.yml
scope_count: 2
scope_names:
- agent-api
- learning
scopes:
- description: Read canonical knowledge
  flows:
  - authorizationCode
  scope: agent-api
- description: Read private saved status, generate private explanations and save flashcards
  flows:
  - authorizationCode
  scope: learning
slug: potto-app-scopes
source_filename: potto-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/potto-app-openapi.yml\nschemes:\n- name: pottoOAuth\n  source: openapi/potto-app-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://potto.app/oauth/authorize\n    tokenUrl: https://potto.app/oauth/token\nscopes:\n- scope: agent-api\n  description: Read canonical knowledge\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/potto-app-openapi.yml\n- scope: learning\n  description: Read private saved status, generate private explanations and save flashcards\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/potto-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/potto-app/scopes/potto-app-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Language Learning
- Japanese
- Education
- Mobile App
- Culture
token_bound: false
token_urls:
- https://potto.app/oauth/token
---
