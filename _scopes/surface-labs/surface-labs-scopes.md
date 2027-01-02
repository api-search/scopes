---
api_specs:
- filename: surface-labs-openapi-generated.yml
  format: yaml
  label: Surface Forms API
  slug: surface-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surface-labs/openapi/_ae-authored/surface-labs-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Surface Labs Scopes
name_suffix: OAuth Scopes
note: The docs publish no scopes reference page; MCP access is narrowed with ?readonly=1 and ?tools= on the server URL rather than with OAuth scopes.
oauth_evidence: true
overview: 'Surface Labs publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Surface Labs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Surface Labs
provider_slug: surface-labs
schemes: []
scope_count: 1
scope_names:
- mcp:read,mcp:write
scopes:
- description: The single scopes_supported value served verbatim (one comma-joined string) by both the authorization-server and protected-resource metadata documents.
  flows: []
  scope: mcp:read,mcp:write
slug: surface-labs-scopes
source_filename: surface-labs-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://app.withsurface.com/.well-known/oauth-authorization-server\nname: Surface Labs OAuth scopes\napplies_to: https://app.withsurface.com/mcp\nscopes:\n- name: mcp:read,mcp:write\n  description: The single scopes_supported value served verbatim (one comma-joined string) by both the authorization-server and protected-resource metadata documents.\n  source: https://app.withsurface.com/.well-known/oauth-protected-resource\nnote: The docs publish no scopes reference page; MCP access is narrowed with ?readonly=1 and ?tools= on the server URL rather than with OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/surface-labs/scopes/surface-labs-scopes.yml
summary_line: 1 scope
tags:
- Company
- Marketing
- Lead Generation
- Forms
- Lead Routing
- Scheduling
- Data Enrichment
- Artificial Intelligence
- AI Agents
- MCP
- B2B
- Sales
token_bound: false
token_urls: []
---
