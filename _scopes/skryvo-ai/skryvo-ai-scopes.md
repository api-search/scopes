---
api_specs:
- filename: skryvo-ai-openapi.yml
  format: yaml
  label: Skryvo API
  slug: skryvo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skryvo-ai/openapi/skryvo-ai-openapi.yml
authorization_urls:
- https://api.skryvo.ai/oauth/authorize
description: ''
docs: https://skryvo.ai/docs/api/overview/
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Skryvo Scopes
name_suffix: OAuth Scopes
note: 'The docs state: "The scope is `skryvo`." A single coarse scope; per-call permissions follow the member role (admin, editor, reviewer) and brand assignment.'
oauth_evidence: true
overview: 'Skryvo publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Skryvo API on a user''s behalf.


  Tokens are issued from https://api.skryvo.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Skryvo
provider_slug: skryvo-ai
schemes:
- description: 'Sign-in for apps: register at /oauth/register, then authorization code with PKCE (S256). Access tokens (sko_…) last an hour; refresh tokens rotate.'
  flows:
  - authorizationUrl: https://api.skryvo.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.skryvo.ai/oauth/token
  name: oauth
  source: openapi/skryvo-ai-openapi.yml
scope_count: 1
scope_names:
- skryvo
scopes:
- description: Act for the signed-in person in Skryvo.
  flows:
  - authorizationCode
  scope: skryvo
slug: skryvo-ai-scopes
source_filename: skryvo-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skryvo.ai/docs/api/overview/\nschemes:\n- name: oauth\n  source: openapi/skryvo-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.skryvo.ai/oauth/authorize\n    tokenUrl: https://api.skryvo.ai/oauth/token\n  description: 'Sign-in for apps: register at /oauth/register, then authorization code with PKCE (S256). Access\n    tokens (sko_…) last an hour; refresh tokens rotate.'\nscopes:\n- scope: skryvo\n  description: Act for the signed-in person in Skryvo.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skryvo-ai-openapi.yml\ndocs: https://skryvo.ai/docs/api/overview/\nnote: 'The docs state: \"The scope is `skryvo`.\" A single coarse scope; per-call permissions follow the member role\n  (admin, editor, reviewer) and brand assignment.'\n"
source_yaml_url: https://artifacts.apis.io/skryvo-ai/scopes/skryvo-ai-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Artificial Intelligence
- Content Creation
- Social Media
- Publishing
- Marketing
- MCP
- AI Agents
token_bound: false
token_urls:
- https://api.skryvo.ai/oauth/token
---
