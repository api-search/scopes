---
api_specs:
- filename: popl-events-api-openapi.yml
  format: yaml
  label: Popl Events API
  slug: popl-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popl/openapi/popl-events-api-openapi.yml
- filename: popl-pub-api-openapi.yml
  format: yaml
  label: Popl Pub API
  slug: popl-pub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/popl/openapi/popl-pub-api-openapi.yml
authorization_urls: []
description: ''
docs: https://popl.co/mcp.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Popl Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Popl publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Popl API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Popl
provider_slug: popl
schemes: []
scope_count: 2
scope_names:
- popl:enrich
- events
scopes:
- description: Popl Enrichment MCP access (scopes_supported on mcp.popl.co OAuth metadata).
  flows: []
  scope: popl:enrich
- description: Target MCP access (scopes_supported on target.popl.co OAuth metadata).
  flows: []
  scope: events
slug: popl-scopes
source_filename: popl-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://mcp.popl.co/.well-known/oauth-authorization-server; https://target.popl.co/.well-known/oauth-authorization-server\nscopes:\n- name: popl:enrich\n  description: Popl Enrichment MCP access (scopes_supported on mcp.popl.co OAuth metadata).\n  server: https://mcp.popl.co/\n- name: events\n  description: Target MCP access (scopes_supported on target.popl.co OAuth metadata).\n  server: https://target.popl.co\ndocs: https://popl.co/mcp.md\n"
source_yaml_url: https://artifacts.apis.io/popl/scopes/popl-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Event Lead Capture
- Trade Shows
- Lead Generation
- Digital Business Cards
- CRM Integration
- Data Enrichment
- MCP
- Sales Prospecting
token_bound: false
token_urls: []
---
