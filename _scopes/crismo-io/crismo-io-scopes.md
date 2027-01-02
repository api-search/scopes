---
api_specs:
- filename: crismo-io-openapi-generated.yml
  format: yaml
  label: crismo REST API
  slug: crismo-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crismo-io/openapi/_ae-authored/crismo-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://www.crismo.io/docs/claude
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: crismo Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'crismo publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the crismo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: crismo
provider_slug: crismo-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the crismo remote MCP server on behalf of the signed-in person; effective rights follow that person's workspace role and plan, checked on every request.
  flows: []
  scope: mcp
slug: crismo-io-scopes
source_filename: crismo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: crismo OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://mcp.crismo.io/.well-known/oauth-authorization-server; https://mcp.crismo.io/.well-known/oauth-protected-resource/mcp\ndocs: https://www.crismo.io/docs/claude\nscopes:\n- name: mcp\n  description: Access to the crismo remote MCP server on behalf of the signed-in person; effective rights follow that person's workspace role and plan, checked on every request.\n  applies_to: https://mcp.crismo.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/crismo-io/scopes/crismo-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- BPMN
- Process Modeling
- Process Mining
- MCP
- AI Agents
- Business Process Management
token_bound: false
token_urls: []
---
