---
api_specs:
- filename: everygen-ai-com-openapi-generated.yml
  format: yaml
  label: EveryGen Automation API
  slug: everygen-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everygen-ai-com/openapi/_ae-authored/everygen-ai-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://github.com/bytevirts/everygen-integrations/blob/main/API.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: EveryGen AI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'EveryGen AI publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EveryGen AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EveryGen AI
provider_slug: everygen-ai-com
schemes: []
scope_count: 6
scope_names:
- openid
- profile
- email
- offline_access
- everygen:read
- everygen:create
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Profile claims (name)
  flows: []
  scope: profile
- description: Email claim
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
- description: Account, task status and completed media
  flows: []
  scope: everygen:read
- description: Enqueue a generation up to the explicitly supplied budget
  flows: []
  scope: everygen:create
slug: everygen-ai-com-scopes
source_filename: everygen-ai-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://raw.githubusercontent.com/bytevirts/everygen-integrations/main/API.md\n- https://everygen-ai.com/api/plugin-auth/.well-known/oauth-authorization-server\ndocs: https://github.com/bytevirts/everygen-integrations/blob/main/API.md\nscopes:\n- scope: openid\n  description: OpenID Connect sign-in\n- scope: profile\n  description: Profile claims (name)\n- scope: email\n  description: Email claim\n- scope: offline_access\n  description: Refresh tokens\n- scope: everygen:read\n  description: Account, task status and completed media\n- scope: everygen:create\n  description: Enqueue a generation up to the explicitly supplied budget\n"
source_yaml_url: https://artifacts.apis.io/everygen-ai-com/scopes/everygen-ai-com-scopes.yml
summary_line: 6 scopes
tags:
- Artificial Intelligence
- Video Generation
- Image Generation
- Audio Generation
- Creative Studio
- Machine Learning
token_bound: false
token_urls: []
---
