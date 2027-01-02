---
api_specs:
- filename: mindmap-io-attachments-api-openapi.yml
  format: yaml
  label: mindmap.io Attachments API
  slug: mindmap-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-attachments-api-openapi.yml
- filename: mindmap-io-feedback-api-openapi.yml
  format: yaml
  label: mindmap.io Feedback API
  slug: mindmap-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-feedback-api-openapi.yml
- filename: mindmap-io-generation-api-openapi.yml
  format: yaml
  label: mindmap.io Generation API
  slug: mindmap-io-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-generation-api-openapi.yml
- filename: mindmap-io-maps-api-openapi.yml
  format: yaml
  label: mindmap.io Maps API
  slug: mindmap-io-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-maps-api-openapi.yml
- filename: mindmap-io-nodes-api-openapi.yml
  format: yaml
  label: mindmap.io Nodes API
  slug: mindmap-io-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mindmap-io/openapi/mindmap-io-nodes-api-openapi.yml
authorization_urls: []
description: ''
docs: https://mindmap.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: mindmap.io Scopes
name_suffix: OAuth Scopes
note: Scopes apply to OAuth tokens only; personal access tokens are unscoped and act as the user.
oauth_evidence: true
overview: 'mindmap.io publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the mindmap.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: mindmap.io
provider_slug: mindmap-io
schemes: []
scope_count: 3
scope_names:
- read
- write
- offline_access
scopes:
- description: Read maps, nodes, subtrees and uploaded files.
  flows: []
  scope: read
- description: Everything read allows, plus creating, editing, deleting, publishing, running generation and sending feedback.
  flows: []
  scope: write
- description: Listed in the authorization server metadata; accepted but unnecessary -- every connection is issued a rotating refresh token.
  flows: []
  scope: offline_access
slug: mindmap-io-scopes
source_filename: mindmap-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mindmap.io/auth.md\ndocs: https://mindmap.io/auth.md\nscopes:\n- name: read\n  description: Read maps, nodes, subtrees and uploaded files.\n- name: write\n  description: Everything read allows, plus creating, editing, deleting, publishing, running generation and sending\n    feedback.\n  implies:\n  - read\n- name: offline_access\n  description: Listed in the authorization server metadata; accepted but unnecessary -- every connection is issued\n    a rotating refresh token.\nnote: Scopes apply to OAuth tokens only; personal access tokens are unscoped and act as the user.\n"
source_yaml_url: https://artifacts.apis.io/mindmap-io/scopes/mindmap-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Mind Mapping
- Artificial Intelligence
- Productivity
- MCP
- Agents
- Knowledge Management
token_bound: false
token_urls: []
---
