---
api_specs:
- filename: murmle-io-public-api-api-openapi.yml
  format: yaml
  label: Murmle public API
  slug: murmle-io-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/murmle-io/openapi/murmle-io-public-api-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.murmle.io/integration/rest-api/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Murmle Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to bearer API keys (the OpenAPI declares http bearer, not oauth2). A key created without choosing scopes gets activities:read, sessions:read and results:read. A request that needs a scope the key lacks gets 403 with a detail naming the scope.
oauth_evidence: true
overview: 'Murmle publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Murmle API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Murmle
provider_slug: murmle-io
schemes: []
scope_count: 6
scope_names:
- activities:read
- sessions:read
- sessions:write
- results:read
- outcomes:read
- integrations:register
scopes:
- description: List and read activities. Also required by GET /ping.
  flows: []
  scope: activities:read
- description: List and read sessions.
  flows: []
  scope: sessions:read
- description: Start a session of a published activity, and move it through its questions.
  flows: []
  scope: sessions:write
- description: Live results, the session overview, and response exports.
  flows: []
  scope: results:read
- description: Pull one integration's outcome events. Must be bound to that integration when minted.
  flows: []
  scope: outcomes:read
- description: Register one integration for approval.
  flows: []
  scope: integrations:register
slug: murmle-io-scopes
source_filename: murmle-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.murmle.io/integration/rest-api/\ndocs: https://docs.murmle.io/integration/rest-api/\nnote: Scopes are attached to bearer API keys (the OpenAPI declares http bearer, not oauth2). A key created without choosing scopes gets activities:read, sessions:read and results:read. A request that needs a scope the key lacks gets 403 with a detail naming the scope.\ndefault_scopes: [activities:read, sessions:read, results:read]\nscopes:\n- {name: 'activities:read', description: 'List and read activities. Also required by GET /ping.'}\n- {name: 'sessions:read', description: List and read sessions.}\n- {name: 'sessions:write', description: 'Start a session of a published activity, and move it through its questions.'}\n- {name: 'results:read', description: 'Live results, the session overview, and response exports.'}\n- {name: 'outcomes:read', description: 'Pull one integration''s outcome events. Must be bound to that integration\
  \ when minted.'}\n- {name: 'integrations:register', description: Register one integration for approval.}\nmcp_permissions:\n  source: https://docs.murmle.io/creators/ai-assistants/\n  permissions:\n  - {name: Read activities, edition: Free and up}\n  - {name: Create and edit activities, edition: Free and up}\n  - {name: Run sessions, edition: Basic and up}\n  - {name: Read results, edition: Professional and up}\n"
source_yaml_url: https://artifacts.apis.io/murmle-io/scopes/murmle-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Audience Engagement
- Live Polling
- Quizzes
- Surveys
- Q&A
- Events
- Education
- MCP
token_bound: false
token_urls: []
---
