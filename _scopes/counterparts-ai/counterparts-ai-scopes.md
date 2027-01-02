---
api_specs:
- filename: counterparts-ai-openapi-generated.yml
  format: yaml
  label: Counterparts AI Phone API
  slug: counterparts-ai-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/counterparts-ai/openapi/_ae-authored/counterparts-ai-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://counterparts.ai/phone/for-ai/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Counterparts Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Counterparts publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Counterparts API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Counterparts
provider_slug: counterparts-ai
schemes: []
scope_count: 3
scope_names:
- memory
- openid
- phone
scopes:
- description: Access to the Counterparts Online memory through the MCP connector at https://app.counterparts.ai/mcp.
  flows: []
  scope: memory
- description: OpenID Connect sign-in (claims sub, sid, auth_time, iss).
  flows: []
  scope: openid
- description: Lets a connected app read the person's AI phone messages and send as them.
  flows: []
  scope: phone
slug: counterparts-ai-scopes
source_filename: counterparts-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.counterparts.ai/.well-known/oauth-authorization-server ; https://counterparts.ai/.well-known/oauth-protected-resource/phone/mcp\ndocs: https://counterparts.ai/phone/for-ai/\nscopes:\n- name: memory\n  description: Access to the Counterparts Online memory through the MCP connector at https://app.counterparts.ai/mcp.\n  resource: https://app.counterparts.ai/mcp\n- name: openid\n  description: OpenID Connect sign-in (claims sub, sid, auth_time, iss).\n  resource: https://app.counterparts.ai\n- name: phone\n  description: Lets a connected app read the person's AI phone messages and send as them.\n  resource: https://counterparts.ai/phone/mcp/\n"
source_yaml_url: https://artifacts.apis.io/counterparts-ai/scopes/counterparts-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Artificial Intelligence
- AI Memory
- MCP
- Agents
- Messaging
- Developer Tools
token_bound: false
token_urls: []
---
