---
api_specs:
- filename: wordlift-io-content-generation-completion-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Completion API
  slug: wordlift-io-content-generation-completion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-completion-api-openapi.yml
- filename: wordlift-io-content-generation-fields-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Fields API
  slug: wordlift-io-content-generation-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-fields-api-openapi.yml
- filename: wordlift-io-content-generation-models-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Models API
  slug: wordlift-io-content-generation-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-models-api-openapi.yml
- filename: wordlift-io-content-generation-presets-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Presets API
  slug: wordlift-io-content-generation-presets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-presets-api-openapi.yml
- filename: wordlift-io-content-generation-records-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Records API
  slug: wordlift-io-content-generation-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-records-api-openapi.yml
- filename: wordlift-io-content-generation-records-export-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Records Export API
  slug: wordlift-io-content-generation-records-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-records-export-api-openapi.yml
- filename: wordlift-io-content-generation-renders-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Renders API
  slug: wordlift-io-content-generation-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-renders-api-openapi.yml
- filename: wordlift-io-content-generation-stats-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Stats API
  slug: wordlift-io-content-generation-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-stats-api-openapi.yml
- filename: wordlift-io-content-generation-syncs-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Syncs API
  slug: wordlift-io-content-generation-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-syncs-api-openapi.yml
- filename: wordlift-io-content-generation-word-biases-api-openapi.yml
  format: yaml
  label: WordLift Content Generation Word biases API
  slug: wordlift-io-content-generation-word-biases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generation-word-biases-api-openapi.yml
- filename: wordlift-io-content-generations-api-openapi.yml
  format: yaml
  label: WordLift Content Generations API
  slug: wordlift-io-content-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-content-generations-api-openapi.yml
- filename: wordlift-io-question-and-answer-sets-api-openapi.yml
  format: yaml
  label: WordLift Question and Answer Sets API
  slug: wordlift-io-question-and-answer-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-question-and-answer-sets-api-openapi.yml
- filename: wordlift-io-questions-and-answers-api-openapi.yml
  format: yaml
  label: WordLift Questions and Answers API
  slug: wordlift-io-questions-and-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-questions-and-answers-api-openapi.yml
- filename: wordlift-io-rules-api-openapi.yml
  format: yaml
  label: WordLift Rules API
  slug: wordlift-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-rules-api-openapi.yml
- filename: wordlift-io-smartcontents-api-openapi.yml
  format: yaml
  label: WordLift Smart Contents API
  slug: wordlift-io-smartcontents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wordlift-io/openapi/wordlift-io-smartcontents-api-openapi.yml
authorization_urls:
- https://s.wordlift.io/oauth/authorize/
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: WordLift Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'WordLift publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the WordLift API on a user''s behalf.


  Tokens are issued from https://s.wordlift.io/oauth/token/.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: WordLift
provider_slug: wordlift-io
schemes:
- flows:
  - authorizationUrl: https://s.wordlift.io/oauth/authorize/
    flow: authorizationCode
    tokenUrl: https://s.wordlift.io/oauth/token/
  name: security_oauth2
  source: openapi/wordlift-io-content-generation.yml
scope_count: 1
scope_names:
- basic
scopes:
- description: basic scope
  flows:
  - authorizationCode
  scope: basic
slug: wordlift-io-scopes
source_filename: wordlift-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/wordlift-io-content-generation.yml\nschemes:\n- name: security_oauth2\n  source: openapi/wordlift-io-content-generation.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://s.wordlift.io/oauth/authorize/\n    tokenUrl: https://s.wordlift.io/oauth/token/\nscopes:\n- scope: basic\n  description: basic scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/wordlift-io-content-generation.yml\n"
source_yaml_url: https://artifacts.apis.io/wordlift-io/scopes/wordlift-io-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Artificial Intelligence
- SEO
- Semantic Web
- Knowledge Graph
- Content Optimization
- Company
token_bound: false
token_urls:
- https://s.wordlift.io/oauth/token/
---
