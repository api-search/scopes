---
authorization_urls: []
description: ''
docs: https://bastr.io/mcp.html
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Bastrio Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Bastrio publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Bastrio API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bastrio
provider_slug: bastr-io
schemes: []
scope_count: 10
scope_names:
- approvals:read
- assets:read
- assets:write
- database:read
- database:write
- files:read
- files:write
- network:read
- network:write
- terminal:execute
scopes:
- description: ''
  flows: []
  scope: approvals:read
- description: ''
  flows: []
  scope: assets:read
- description: ''
  flows: []
  scope: assets:write
- description: ''
  flows: []
  scope: database:read
- description: ''
  flows: []
  scope: database:write
- description: ''
  flows: []
  scope: files:read
- description: ''
  flows: []
  scope: files:write
- description: ''
  flows: []
  scope: network:read
- description: ''
  flows: []
  scope: network:write
- description: ''
  flows: []
  scope: terminal:execute
slug: bastr-io-scopes
source_filename: bastr-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Bastrio OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource:\n- https://bastr.io/.well-known/oauth-protected-resource\n- https://bastr.io/.well-known/oauth-authorization-server\ndocs: https://bastr.io/mcp.html\nresource: https://bastr.io/api/mcp\nauthorization_server: https://bastr.io/api/mcp/oauth\nscopes:\n- name: approvals:read\n  resource: approvals\n  access: read\n- name: assets:read\n  resource: assets\n  access: read\n- name: assets:write\n  resource: assets\n  access: write\n- name: database:read\n  resource: database\n  access: read\n- name: database:write\n  resource: database\n  access: write\n- name: files:read\n  resource: files\n  access: read\n- name: files:write\n  resource: files\n  access: write\n- name: network:read\n  resource: network\n  access: read\n- name: network:write\n  resource: network\n  access: write\n- name: terminal:execute\n  resource: terminal\n  access: execute\n"
source_yaml_url: https://artifacts.apis.io/bastr-io/scopes/bastr-io-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Remote Access
- SSH
- SFTP
- Remote Desktop
- Database
- MCP
- Infrastructure Management
- DevOps
token_bound: false
token_urls: []
---
