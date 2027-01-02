---
authorization_urls: []
description: ''
docs: https://app.parameter.ai/docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Parameter Scopes
name_suffix: OAuth Scopes
note: Scope names are read verbatim from scopes_supported in both metadata documents; the documentation page that would describe them (resource_documentation) is behind the customer login, so no descriptions are recorded.
oauth_evidence: true
overview: 'Parameter publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Parameter API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Parameter
provider_slug: parameter
schemes: []
scope_count: 5
scope_names:
- findings:read
- findings:write
- scans:read
- profile:read
- reports:export
scopes:
- description: ''
  flows: []
  scope: findings:read
- description: ''
  flows: []
  scope: findings:write
- description: ''
  flows: []
  scope: scans:read
- description: ''
  flows: []
  scope: profile:read
- description: ''
  flows: []
  scope: reports:export
slug: parameter-scopes
source_filename: parameter-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-23''

  method: probed

  source:

  - https://app.parameter.ai/.well-known/oauth-protected-resource

  - https://app.parameter.ai/.well-known/oauth-authorization-server

  docs: https://app.parameter.ai/docs

  note: Scope names are read verbatim from scopes_supported in both metadata documents; the documentation page that would describe them (resource_documentation) is behind the customer login, so no descriptions are recorded.

  resource: https://app.parameter.ai/api/mcp

  scopes:

  - name: findings:read

  - name: findings:write

  - name: scans:read

  - name: profile:read

  - name: reports:export

  '
source_yaml_url: https://artifacts.apis.io/parameter/scopes/parameter-scopes.yml
summary_line: 5 scopes
tags:
- Pentesting
- Cloud Security
- Attack Surface Management
- Vulnerability Scanning
- API Security
- Web Application Security
- Red team as a service
- Supply Chain Security
- MCP
- Security
token_bound: false
token_urls: []
---
