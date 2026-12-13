---
api_specs:
- filename: area2-openapi-generated.yml
  format: yaml
  label: Area2 Perception Gateway API
  slug: area2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/area2/openapi/_ae-authored/area2-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://developer.area2.ai/docs/api/relay/state
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Area2 Scopes
name_suffix: OAuth Scopes
note: Scopes are set by the client profile and embedded in DevJWT claims ("Scopes and allowed origins are set by your client profile and embedded in the token claims"); they are not requested per call.
oauth_evidence: true
overview: 'Area2 publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Area2 API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Area2
provider_slug: area2
schemes: []
scope_count: 6
scope_names:
- a2:capture
- a2:actions:productivity
- a2:actions:summary
- a2:sessions:write
- a2:state:read
- a2:actions:open
scopes:
- description: Submit capture payloads. Listed in the authorization server metadata scopes_supported; required for Open Presence ("Required scopes are a2:capture and a2:actions:open").
  flows: []
  scope: a2:capture
- description: Listed in scopes_supported (authorization server metadata); action scope.
  flows: []
  scope: a2:actions:productivity
- description: Listed in scopes_supported; action scope (the docs example action is "a2_summary").
  flows: []
  scope: a2:actions:summary
- description: Listed in scopes_supported (authorization server metadata).
  flows: []
  scope: a2:sessions:write
- description: Required by POST /v2/state and POST /v2/resolve-user ("Requires a2:state:read scope in your DevJWT").
  flows: []
  scope: a2:state:read
- description: Required with a2:capture for the Open Presence a2_open action.
  flows: []
  scope: a2:actions:open
slug: area2-scopes
source_filename: area2-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://auth.area2-ai.com/.well-known/oauth-authorization-server\ndocs: https://developer.area2.ai/docs/api/relay/state\nscopes:\n- name: a2:capture\n  description: Submit capture payloads. Listed in the authorization server metadata scopes_supported; required for Open Presence (\"Required scopes are a2:capture and a2:actions:open\").\n  source: https://auth.area2-ai.com/.well-known/oauth-authorization-server\n- name: a2:actions:productivity\n  description: Listed in scopes_supported (authorization server metadata); action scope.\n  source: https://auth.area2-ai.com/.well-known/oauth-authorization-server\n- name: a2:actions:summary\n  description: Listed in scopes_supported; action scope (the docs example action is \"a2_summary\").\n  source: https://auth.area2-ai.com/.well-known/oauth-authorization-server\n- name: a2:sessions:write\n  description: Listed in scopes_supported (authorization server metadata).\n  source: https://auth.area2-ai.com/.well-known/oauth-authorization-server\n\
  - name: a2:state:read\n  description: Required by POST /v2/state and POST /v2/resolve-user (\"Requires a2:state:read scope in your DevJWT\").\n  source: https://developer.area2.ai/docs/api/relay/state\n  operations: [post_v2_state, post_v2_resolve_user]\n- name: a2:actions:open\n  description: Required with a2:capture for the Open Presence a2_open action.\n  source: https://openpresence.area2.ai/developers/quickstart.html\n  operations: [post_v2_capture]\nnote: Scopes are set by the client profile and embedded in DevJWT claims (\"Scopes and allowed origins are set by your client profile and embedded in the token claims\"); they are not requested per call.\n"
source_yaml_url: https://artifacts.apis.io/area2/scopes/area2-scopes.yml
summary_line: 6 scopes
tags:
- Presence
- Artificial Intelligence
- Interaction
- Privacy
- Developers
- Assistant
- Human-Computer Interaction
- Agents
- Typing Dynamics
- Context
token_bound: false
token_urls: []
---
