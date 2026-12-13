---
authorization_urls: []
description: ''
docs: https://skiffly.dev/docs/guides/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Skiffly Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Skiffly publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Skiffly API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Skiffly
provider_slug: skiffly-dev
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: view projects, services, deployments, logs, variables
  flows: []
  scope: read
- description: deploy, change variables and settings, add domains and volumes
  flows: []
  scope: write
slug: skiffly-dev-scopes
source_filename: skiffly-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://skiffly.dev/docs/guides/mcp.md\ndocs: https://skiffly.dev/docs/guides/mcp\napplies_to: OAuth 2.1 authorization of the remote MCP server (https://mcp.skiffly.dev/mcp); workspace API tokens take the same read/write scopes\nscopes:\n- name: read\n  description: view projects, services, deployments, logs, variables\n- name: write\n  description: deploy, change variables and settings, add domains and volumes\n"
source_yaml_url: https://artifacts.apis.io/skiffly-dev/scopes/skiffly-dev-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Platform-as-a-Service
- Hosting
- Deployment
- Database
- GraphQL
- MCP
- CLI
- Containers
token_bound: false
token_urls: []
---
