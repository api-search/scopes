---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: derived
name: Webhound Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Webhound publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Webhound API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Webhound
provider_slug: webhound
schemes: []
scope_count: 2
scope_names:
- webhound:api
- webhound:mcp
scopes:
- description: Listed in scopes_supported of the authorization-server and protected-resource metadata; no published description.
  flows: []
  scope: webhound:api
- description: Listed in scopes_supported; the protected-resource metadata names https://api.webhound.ai/api/v2/mcp as the resource. No published description.
  flows: []
  scope: webhound:mcp
slug: webhound-scopes
source_filename: webhound-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: https://api.webhound.ai/.well-known/oauth-authorization-server\nscopes:\n- name: webhound:api\n  description: Listed in scopes_supported of the authorization-server and protected-resource metadata; no published description.\n- name: webhound:mcp\n  description: Listed in scopes_supported; the protected-resource metadata names https://api.webhound.ai/api/v2/mcp as the resource. No published description.\n"
source_yaml_url: https://artifacts.apis.io/webhound/scopes/webhound-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Artificial Intelligence
- Research Agents
- Generative AI
- Search
- Defunct
token_bound: false
token_urls: []
---
