---
api_specs:
- filename: paradigma-admin-api-openapi.yml
  format: yaml
  label: Paradigma Admin API
  slug: paradigma-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-admin-api-openapi.yml
- filename: paradigma-auth-api-openapi.yml
  format: yaml
  label: Paradigma Auth API
  slug: paradigma-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-auth-api-openapi.yml
- filename: paradigma-author-links-api-openapi.yml
  format: yaml
  label: Paradigma Author Links API
  slug: paradigma-author-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-author-links-api-openapi.yml
- filename: paradigma-blobs-api-openapi.yml
  format: yaml
  label: Paradigma Blobs API
  slug: paradigma-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-blobs-api-openapi.yml
- filename: paradigma-credits-api-openapi.yml
  format: yaml
  label: Paradigma Credits API
  slug: paradigma-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-credits-api-openapi.yml
- filename: paradigma-feedback-api-openapi.yml
  format: yaml
  label: Paradigma Feedback API
  slug: paradigma-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-feedback-api-openapi.yml
- filename: paradigma-graphs-api-openapi.yml
  format: yaml
  label: Paradigma Graphs API
  slug: paradigma-graphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-graphs-api-openapi.yml
- filename: paradigma-mcp-api-keys-api-openapi.yml
  format: yaml
  label: Paradigma MCP API Keys API
  slug: paradigma-mcp-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-mcp-api-keys-api-openapi.yml
- filename: paradigma-mcp-api-openapi.yml
  format: yaml
  label: Paradigma MCP API
  slug: paradigma-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-mcp-api-openapi.yml
- filename: paradigma-nodes-api-openapi.yml
  format: yaml
  label: Paradigma Nodes API
  slug: paradigma-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-nodes-api-openapi.yml
- filename: paradigma-repositories-api-openapi.yml
  format: yaml
  label: Paradigma Repositories API
  slug: paradigma-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-repositories-api-openapi.yml
- filename: paradigma-resources-api-openapi.yml
  format: yaml
  label: Paradigma Resources API
  slug: paradigma-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-resources-api-openapi.yml
- filename: paradigma-updates-api-openapi.yml
  format: yaml
  label: Paradigma Updates API
  slug: paradigma-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradigma/openapi/paradigma-updates-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.flywheel.paradigma.inc/mcp/setup
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Paradigma Scopes
name_suffix: OAuth Scopes
note: Scope names are as advertised in scopes_supported; the docs publish no per-scope descriptions, so none are given. The OpenAPI declares only HTTPBearer, not an oauth2 scheme.
oauth_evidence: true
overview: 'Paradigma publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Paradigma API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Paradigma
provider_slug: paradigma
schemes: []
scope_count: 3
scope_names:
- read
- write
- compute
scopes:
- description: ''
  flows: []
  scope: read
- description: ''
  flows: []
  scope: write
- description: ''
  flows: []
  scope: compute
slug: paradigma-scopes
source_filename: paradigma-scopes.yml
source_heading: OAuth Scopes
source_url: https://flywheel.paradigma.inc/.well-known/oauth-protected-resource/mcp-server
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://flywheel.paradigma.inc/.well-known/oauth-authorization-server\nsources:\n- https://flywheel.paradigma.inc/.well-known/oauth-protected-resource/mcp-server\nname: Flywheel OAuth scopes\napplies_to: https://flywheel.paradigma.inc/mcp-server\ndocs: https://docs.flywheel.paradigma.inc/mcp/setup\nscopes:\n- name: read\n  description: null\n- name: write\n  description: null\n- name: compute\n  description: null\nnote: Scope names are as advertised in scopes_supported; the docs publish no per-scope descriptions, so none are given. The OpenAPI declares only HTTPBearer, not an oauth2 scheme.\n"
source_yaml_url: https://artifacts.apis.io/paradigma/scopes/paradigma-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Artificial Intelligence
- Research
- Scientific Discovery
- Knowledge Graph
- MCP
- Agents
- Compute
token_bound: false
token_urls: []
---
