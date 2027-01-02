---
authorization_urls: []
description: ''
docs: https://hanoo.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hanoo Scopes
name_suffix: OAuth Scopes
note: Scope strings are as advertised in the protected-resource and authorization-server metadata and in the 401 WWW-Authenticate challenge; the mapping to the dashboard access labels is from the tool table on the MCP docs page. Reads start selected; creation, deploy, rollback and configuration changes are separate opt-ins.
oauth_evidence: true
overview: 'Hanoo publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hanoo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hanoo
provider_slug: hanoo-io
schemes: []
scope_count: 9
scope_names:
- server.read
- application.read
- deployment.read
- job.read
- application.create
- database.create
- deployment.create
- deployment.rollback
- application.update
scopes:
- description: ''
  flows: []
  scope: server.read
- description: ''
  flows: []
  scope: application.read
- description: ''
  flows: []
  scope: deployment.read
- description: ''
  flows: []
  scope: job.read
- description: ''
  flows: []
  scope: application.create
- description: ''
  flows: []
  scope: database.create
- description: ''
  flows: []
  scope: deployment.create
- description: ''
  flows: []
  scope: deployment.rollback
- description: ''
  flows: []
  scope: application.update
slug: hanoo-io-scopes
source_filename: hanoo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://mcp.hanoo.io/.well-known/oauth-protected-resource/mcp\n- https://mcp.hanoo.io/.well-known/oauth-authorization-server\n- https://hanoo.io/docs/mcp\ndocs: https://hanoo.io/docs/mcp\nnote: Scope strings are as advertised in the protected-resource and authorization-server metadata and in the 401 WWW-Authenticate challenge; the mapping to the dashboard access labels is from the tool table on the MCP docs page. Reads start selected; creation, deploy, rollback and configuration changes are separate opt-ins.\nscopes:\n- name: server.read\n  access_label: Servers\n  kind: read\n- name: application.read\n  access_label: Applications\n  kind: read\n- name: deployment.read\n  access_label: Deployments\n  kind: read\n- name: job.read\n  access_label: Operations\n  kind: read\n- name: application.create\n  access_label: Create applications\n  kind: write\n- name: database.create\n  access_label: optionally create databases\n \
  \ kind: write\n- name: deployment.create\n  access_label: Trigger deployments\n  kind: write\n- name: deployment.rollback\n  access_label: Roll back releases\n  kind: write\n- name: application.update\n  access_label: Change application settings\n  kind: write\n"
source_yaml_url: https://artifacts.apis.io/hanoo-io/scopes/hanoo-io-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Hosting
- Self-Hosting
- Server Management
- Deployment
- MCP
- AI Agents
- Platform-as-a-Service
- DevOps
token_bound: false
token_urls: []
---
