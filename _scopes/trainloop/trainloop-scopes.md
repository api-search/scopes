---
api_specs:
- filename: trainloop-public-api-api-openapi.yml
  format: yaml
  label: TrainLoop Public API
  slug: trainloop-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainloop/openapi/trainloop-public-api-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: TrainLoop Scopes
name_suffix: OAuth Scopes
note: 'scopes_supported from the MCP protected-resource metadata. Authorization is team/role based on the platform (README: "An agent can do only what you may do on the platform"); no fine-grained API scopes are published.'
oauth_evidence: true
overview: 'TrainLoop publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the TrainLoop API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TrainLoop
provider_slug: trainloop
schemes: []
scope_count: 3
scope_names:
- openid
- profile
- email
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email claim
  flows: []
  scope: email
slug: trainloop-scopes
source_filename: trainloop-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.trainloop.ai/v1/mcp/.well-known/oauth-protected-resource\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile claims\n- name: email\n  description: Email claim\nnote: 'scopes_supported from the MCP protected-resource metadata. Authorization is team/role based on the platform (README: \"An agent can do only what you may do on the platform\"); no fine-grained API scopes\n  are published.'\n"
source_yaml_url: https://artifacts.apis.io/trainloop/scopes/trainloop-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Model Training
- Evaluation
- Reinforcement Learning
- MCP
token_bound: false
token_urls: []
---
