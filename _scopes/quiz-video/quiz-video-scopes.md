---
api_specs:
- filename: quiz-video-account-api-openapi.yml
  format: yaml
  label: Quiz.video Account API
  slug: quiz-video-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-account-api-openapi.yml
- filename: quiz-video-flashcards-api-openapi.yml
  format: yaml
  label: Quiz.video Flashcards API
  slug: quiz-video-flashcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-flashcards-api-openapi.yml
- filename: quiz-video-hooks-api-openapi.yml
  format: yaml
  label: Quiz.video Hooks API
  slug: quiz-video-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-hooks-api-openapi.yml
- filename: quiz-video-media-api-openapi.yml
  format: yaml
  label: Quiz.video Media API
  slug: quiz-video-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-media-api-openapi.yml
- filename: quiz-video-questions-api-openapi.yml
  format: yaml
  label: Quiz.video Questions API
  slug: quiz-video-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-questions-api-openapi.yml
- filename: quiz-video-quizzes-api-openapi.yml
  format: yaml
  label: Quiz.video Quizzes API
  slug: quiz-video-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-quizzes-api-openapi.yml
- filename: quiz-video-renders-api-openapi.yml
  format: yaml
  label: Quiz.video Renders API
  slug: quiz-video-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-renders-api-openapi.yml
- filename: quiz-video-status-api-openapi.yml
  format: yaml
  label: Quiz.video Status API
  slug: quiz-video-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-status-api-openapi.yml
- filename: quiz-video-templates-api-openapi.yml
  format: yaml
  label: Quiz.video Templates API
  slug: quiz-video-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-video/openapi/quiz-video-templates-api-openapi.yml
authorization_urls:
- https://www.quiz.video/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Quiz.video Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Quiz.video publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Quiz.video API on a user''s behalf.


  Tokens are issued from https://www.quiz.video/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Quiz.video
provider_slug: quiz-video
schemes:
- flows:
  - authorizationUrl: https://www.quiz.video/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://www.quiz.video/api/auth/oauth2/token
  name: OAuth2
  source: openapi/quiz-video-openapi.json
scope_count: 2
scope_names:
- api:read
- api:write
scopes:
- description: Read Quiz.Video API resources.
  flows:
  - authorizationCode
  scope: api:read
- description: Create and update Quiz.Video API resources.
  flows:
  - authorizationCode
  scope: api:write
slug: quiz-video-scopes
source_filename: quiz-video-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/quiz-video-openapi.json\nschemes:\n- name: OAuth2\n  source: openapi/quiz-video-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.quiz.video/api/auth/oauth2/authorize\n    tokenUrl: https://www.quiz.video/api/auth/oauth2/token\nscopes:\n- scope: api:read\n  description: Read Quiz.Video API resources.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/quiz-video-openapi.json\n- scope: api:write\n  description: Create and update Quiz.Video API resources.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/quiz-video-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/quiz-video/scopes/quiz-video-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Artificial Intelligence
- Video
- Quiz
- Short-form
- Social Media
- Company
token_bound: false
token_urls:
- https://www.quiz.video/api/auth/oauth2/token
---
