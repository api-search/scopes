---
api_specs:
- filename: tilo-api-openapi-generated.yml
  format: yaml
  label: Tilo API
  slug: tilo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilo/openapi/_ae-authored/tilo-api-openapi-generated.yml
- filename: tilo-app-registry-openapi-generated.yml
  format: yaml
  label: Tilo App Registry
  slug: tilo-app-registry
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tilo/openapi/_ae-authored/tilo-app-registry-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.tilo.so/developers/sdk-wire/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Tilo Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Tilo publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tilo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tilo
provider_slug: tilo
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the Tilo MCP server (the only scope in scopes_supported of the protected-resource and authorization-server metadata).
  flows: []
  scope: mcp
slug: tilo-scopes
source_filename: tilo-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Tilo OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://mcp.tilo.sh/.well-known/oauth-protected-resource\ndocs: https://docs.tilo.so/developers/sdk-wire/\nscopes:\n- name: mcp\n  description: Access to the Tilo MCP server (the only scope in scopes_supported of the protected-resource and authorization-server metadata).\n  resource: https://mcp.tilo.sh\n"
source_yaml_url: https://artifacts.apis.io/tilo/scopes/tilo-scopes.yml
summary_line: 1 scope
tags:
- Company
- Operating System
- AI Agents
- MCP
- Collaboration
- Open Source
- Developer Tools
- Workspace
- Linux
token_bound: false
token_urls: []
---
