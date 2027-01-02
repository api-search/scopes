---
api_specs:
- filename: trainy-auth-api-openapi.yml
  format: yaml
  label: Trainy Auth API
  slug: trainy-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-auth-api-openapi.yml
- filename: trainy-dashboards-api-openapi.yml
  format: yaml
  label: Trainy Dashboards API
  slug: trainy-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-dashboards-api-openapi.yml
- filename: trainy-projects-api-openapi.yml
  format: yaml
  label: Trainy Projects API
  slug: trainy-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-projects-api-openapi.yml
- filename: trainy-runs-api-openapi.yml
  format: yaml
  label: Trainy Runs API
  slug: trainy-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trainy/openapi/trainy-runs-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.trainy.ai/pluto/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Trainy Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Trainy publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Trainy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Trainy
provider_slug: trainy
schemes: []
scope_count: 1
scope_names:
- mcp:tools
scopes:
- description: Access the Pluto MCP server tools (advertised in scopes_supported of the protected-resource and authorization-server metadata).
  flows: []
  scope: mcp:tools
slug: trainy-scopes
source_filename: trainy-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Pluto MCP OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://pluto-mcp.trainy.ai/.well-known/oauth-protected-resource/mcp/\ndocs: https://docs.trainy.ai/pluto/mcp\nscopes:\n- name: mcp:tools\n  description: Access the Pluto MCP server tools (advertised in scopes_supported of the protected-resource and authorization-server metadata).\n  applies_to: https://pluto-mcp.trainy.ai/mcp/\n"
source_yaml_url: https://artifacts.apis.io/trainy/scopes/trainy-scopes.yml
summary_line: 1 scope
tags:
- Company
- Machine Learning
- MLOps
- Experiment Tracking
- GPU
- Kubernetes
- AI Infrastructure
- MCP
token_bound: false
token_urls: []
---
