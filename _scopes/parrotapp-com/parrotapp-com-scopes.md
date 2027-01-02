---
api_specs:
- filename: parrotapp-com-openapi-generated.yml
  format: yaml
  label: Parrot Learner API
  slug: parrot-learner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parrotapp-com/openapi/_ae-authored/parrotapp-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://www.parrotapp.com/ai-connector
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Parrot Scopes
name_suffix: OAuth Scopes
note: scopes_supported in the authorization server and protected resource metadata are exactly learner:read and learner:write. Tools that need learner:write return an error asking the user to reconnect with more access if the token only has learner:read.
oauth_evidence: true
overview: 'Parrot publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Parrot API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Parrot
provider_slug: parrotapp-com
schemes: []
scope_count: 2
scope_names:
- learner:read
- learner:write
scopes:
- description: level, streak, word lists
  flows: []
  scope: learner:read
- description: save words, record practice
  flows: []
  scope: learner:write
slug: parrotapp-com-scopes
source_filename: parrotapp-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://www.parrotapp.com/ai-connector\n- https://prod.parrotapp.com/.well-known/oauth-authorization-server\ndocs: https://www.parrotapp.com/ai-connector\nscopes:\n- name: learner:read\n  description: level, streak, word lists\n  operations:\n  - get_v1_learner\n  - get_v1_learner_words\n  tools:\n  - get_learner_context\n  - list_learning_words\n  - list_known_words\n- name: learner:write\n  description: save words, record practice\n  operations:\n  - put_v1_learner_words\n  - post_v1_learner_practice\n  tools:\n  - set_word_status\n  - record_practice_today\nnote: scopes_supported in the authorization server and protected resource metadata are exactly learner:read and learner:write. Tools that need learner:write return an error asking the user to reconnect with more access if the token only has learner:read.\n"
source_yaml_url: https://artifacts.apis.io/parrotapp-com/scopes/parrotapp-com-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Language Learning
- Education
- Consumer App
- MCP
- OAuth
- Spanish
- Artificial Intelligence
token_bound: false
token_urls: []
---
