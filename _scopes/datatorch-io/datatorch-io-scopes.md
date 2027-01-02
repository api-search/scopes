---
authorization_urls: []
description: ''
docs: https://datatorch.io/resources/connect-an-assistant
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: DataTorch Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'DataTorch publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the DataTorch API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DataTorch
provider_slug: datatorch-io
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- offline_access
scopes:
- description: Read access to the project over the MCP server (advertised in authorization-server and protected-resource metadata).
  flows: []
  scope: mcp:read
- description: Write access to the project over the MCP server.
  flows: []
  scope: mcp:write
- description: Refresh tokens (authorization server metadata only).
  flows: []
  scope: offline_access
slug: datatorch-io-scopes
source_filename: datatorch-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://datatorch.io/.well-known/oauth-authorization-server\n- https://datatorch.io/.well-known/oauth-protected-resource\ndocs: https://datatorch.io/resources/connect-an-assistant\nscopes:\n- name: mcp:read\n  description: Read access to the project over the MCP server (advertised in authorization-server and protected-resource metadata).\n- name: mcp:write\n  description: Write access to the project over the MCP server.\n- name: offline_access\n  description: Refresh tokens (authorization server metadata only).\nkey_scopes:\n  note: API keys created in Access Tokens can be scoped to one project, Read only, or both; a scoped key cannot register a\n    runner, create projects or keys, or change account settings.\n  source: https://datatorch.io/resources/connect-an-assistant\n"
source_yaml_url: https://artifacts.apis.io/datatorch-io/scopes/datatorch-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Image Annotation
- Computer Vision
- Machine Learning
- Datasets
- Microscopy
- GraphQL
- MCP
- Pipelines
token_bound: false
token_urls: []
---
