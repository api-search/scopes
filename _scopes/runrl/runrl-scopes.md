---
api_specs:
- filename: runrl-openapi-generated.yml
  format: yaml
  label: RunRL REST API
  slug: runrl-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runrl/openapi/_ae-authored/runrl-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.runrl.com/rest-api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: RunRL Scopes
name_suffix: OAuth Scopes
note: RunRL API keys (not OAuth) carry scopes; keys are created in Settings -> API Keys or via POST /keys.
oauth_evidence: true
overview: 'RunRL publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the RunRL API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: RunRL
provider_slug: runrl
schemes: []
scope_count: 3
scope_names:
- read
- write
- admin
scopes:
- description: Fetch runs, files, metrics, search, validation
  flows: []
  scope: read
- description: Create/update runs, files, tools, shared configurations, deployments
  flows: []
  scope: write
- description: Reserved for platform administration (billing, user management)
  flows: []
  scope: admin
slug: runrl-scopes
source_filename: runrl-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.runrl.com/rest-api\ndocs: https://docs.runrl.com/rest-api\nnote: RunRL API keys (not OAuth) carry scopes; keys are created in Settings -> API Keys or via POST /keys.\nscopes:\n- name: read\n  description: Fetch runs, files, metrics, search, validation\n- name: write\n  description: Create/update runs, files, tools, shared configurations, deployments\n- name: admin\n  description: Reserved for platform administration (billing, user management)\n"
source_yaml_url: https://artifacts.apis.io/runrl/scopes/runrl-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Reinforcement Learning
- LLM Training
- Fine-Tuning
- MCP
token_bound: false
token_urls: []
---
