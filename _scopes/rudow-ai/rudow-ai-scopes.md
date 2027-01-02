---
api_specs:
- filename: rudow-ai-openapi-generated.yml
  format: yaml
  label: Rudow Ingest API
  slug: rudow-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rudow-ai/openapi/_ae-authored/rudow-ai-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://rudow.ai/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Rudow Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Rudow publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Rudow API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Rudow
provider_slug: rudow-ai
schemes: []
scope_count: 1
scope_names:
- rudow
scopes:
- description: Single OAuth scope advertised for the MCP resource. At consent the user picks all projects or only chosen projects; the connection can read logs and incidents, create projects and ingest keys, resolve incidents and edit post-mortems.
  flows: []
  scope: rudow
slug: rudow-ai-scopes
source_filename: rudow-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.rudow.ai/.well-known/oauth-protected-resource\n- https://api.rudow.ai/.well-known/oauth-authorization-server\ndocs: https://rudow.ai/docs/mcp\nscopes:\n- name: rudow\n  description: Single OAuth scope advertised for the MCP resource. At consent the user picks all projects or only\n    chosen projects; the connection can read logs and incidents, create projects and ingest keys, resolve incidents\n    and edit post-mortems.\n"
source_yaml_url: https://artifacts.apis.io/rudow-ai/scopes/rudow-ai-scopes.yml
summary_line: 1 scope
tags:
- Observability
- Logging
- Log Management
- Incident Management
- MCP
- AI Agents
- Monitoring
- Developer Tools
token_bound: false
token_urls: []
---
