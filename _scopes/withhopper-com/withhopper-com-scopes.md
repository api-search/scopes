---
api_specs:
- filename: withhopper-com-openapi-generated.yml
  format: yaml
  label: Hopper API
  slug: hopper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withhopper-com/openapi/_ae-authored/withhopper-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.withhopper.com/mcp-connector
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hopper Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Hopper publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hopper API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hopper
provider_slug: withhopper-com
schemes: []
scope_count: 4
scope_names:
- account:read
- keys:write
- audio
- api
scopes:
- description: get_account (MCP connector)
  flows: []
  scope: account:read
- description: create_api_key (MCP connector)
  flows: []
  scope: keys:write
- description: speech and transcription on your credits (MCP connector)
  flows: []
  scope: audio
- description: Listed in scopes_supported of the served OAuth protected-resource metadata; not described in the docs
  flows: []
  scope: api
slug: withhopper-com-scopes
source_filename: withhopper-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.withhopper.com/mcp-connector\ndocs: https://docs.withhopper.com/mcp-connector\nauthorization_server: https://withhopper.com\nprotected_resource_metadata:\n  url: https://withhopper.com/.well-known/oauth-protected-resource\n  resource: https://api.withhopper.com/\n  scopes_supported:\n  - api\nscopes:\n- name: account:read\n  description: get_account (MCP connector)\n  source: https://docs.withhopper.com/mcp-connector\n- name: keys:write\n  description: create_api_key (MCP connector)\n  source: https://docs.withhopper.com/mcp-connector\n- name: audio\n  description: speech and transcription on your credits (MCP connector)\n  source: https://docs.withhopper.com/mcp-connector\n- name: api\n  description: Listed in scopes_supported of the served OAuth protected-resource metadata; not described in the docs\n  source: https://withhopper.com/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/withhopper-com/scopes/withhopper-com-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Inference
- Voice
- Speech-to-Text
- Text-to-Speech
- LLM
- Voice Agents
- MCP
token_bound: false
token_urls: []
---
