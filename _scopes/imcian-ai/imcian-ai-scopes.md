---
api_specs:
- filename: imcian-ai-well-known-api-openapi.yml
  format: yaml
  label: Cian .well Known API
  slug: imcian-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imcian-ai/openapi/imcian-ai-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: https://imcian.ai/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Cian Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Cian publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Cian API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Cian
provider_slug: imcian-ai
schemes: []
scope_count: 1
scope_names:
- readiness:read
scopes:
- description: Returns the selected site's original and latest saved scores and scan dates.
  flows: []
  scope: readiness:read
slug: imcian-ai-scopes
source_filename: imcian-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://imcian.ai/.well-known/oauth-protected-resource; https://imcian.ai/auth.md\ndocs: https://imcian.ai/auth.md\nscopes:\n- name: readiness:read\n  description: Returns the selected site's original and latest saved scores and scan dates.\n  resource: https://imcian.ai\n  endpoint: GET https://imcian.ai/agent-api/readiness\n"
source_yaml_url: https://artifacts.apis.io/imcian-ai/scopes/imcian-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- Artificial Intelligence
- AI Agents
- Websites
- MCP
- A2A
- Wales
- Conversational AI
token_bound: false
token_urls: []
---
