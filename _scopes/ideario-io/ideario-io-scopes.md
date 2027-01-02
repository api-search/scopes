---
api_specs:
- filename: ideario-io-collections-api-openapi.yml
  format: yaml
  label: Ideario Collections API
  slug: ideario-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ideario-io/openapi/ideario-io-collections-api-openapi.yml
- filename: ideario-io-ideas-api-openapi.yml
  format: yaml
  label: Ideario Ideas API
  slug: ideario-io-ideas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ideario-io/openapi/ideario-io-ideas-api-openapi.yml
authorization_urls: []
description: ''
docs: https://ideario.io/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Ideario Scopes
name_suffix: OAuth Scopes
note: The REST API uses a Bearer API key whose permissions are picked when the key is made; the MCP server uses OAuth and its protected-resource metadata advertises ideas:read and ideas:write.
oauth_evidence: true
overview: 'Ideario publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ideario API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ideario
provider_slug: ideario-io
schemes: []
scope_count: 3
scope_names:
- ideas:read
- ideas:write
- ai:develop
scopes:
- description: Reads ideas, write-ups, and folders. (Help label - "Read your ideas and documents".)
  flows: []
  scope: ideas:read
- description: Creates and changes them. (Help label - "Create and change ideas".)
  flows: []
  scope: ideas:write
- description: Lets Ideario think about an idea for you, using the plan's monthly Ideario Intelligence. (Help label - "Develop ideas with Ideario Intelligence".)
  flows: []
  scope: ai:develop
slug: ideario-io-scopes
source_filename: ideario-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Ideario permissions\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://ideario.io/developers\ndocs: https://ideario.io/developers\nnote: The REST API uses a Bearer API key whose permissions are picked when the key is made; the MCP server uses OAuth and its protected-resource metadata advertises ideas:read and ideas:write.\nscopes:\n- name: ideas:read\n  description: Reads ideas, write-ups, and folders. (Help label - \"Read your ideas and documents\".)\n  surfaces: [api-key, mcp-oauth]\n- name: ideas:write\n  description: Creates and changes them. (Help label - \"Create and change ideas\".)\n  surfaces: [api-key, mcp-oauth]\n- name: ai:develop\n  description: Lets Ideario think about an idea for you, using the plan's monthly Ideario Intelligence. (Help label - \"Develop ideas with Ideario Intelligence\".)\n  surfaces: [api-key]\nevidence:\n- https://ideario.io/help/api-keys\n- https://app.ideario.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/ideario-io/scopes/ideario-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Ideas
- Productivity
- Writing
- Artificial Intelligence
- MCP
- Note Taking
- Planning
token_bound: false
token_urls: []
---
