---
authorization_urls: []
description: ''
docs: https://docs.easydiagram.io/integrations/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: EasyDiagram Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'EasyDiagram publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EasyDiagram API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EasyDiagram
provider_slug: easydiagram-io
schemes: []
scope_count: 4
scope_names:
- diagrams:read
- diagrams:write
- comments:write
- offline_access
scopes:
- description: Read diagrams (scope advertised by the MCP protected resource; read-only connections cannot save diagram changes per the troubleshooting docs).
  flows: []
  scope: diagrams:read
- description: 'Create and update diagrams. create_diagram states "The token needs diagrams:write"; docs: "Writing diagrams requires write permission."'
  flows: []
  scope: diagrams:write
- description: Write review comments (scope name as advertised; the docs do not describe it further).
  flows: []
  scope: comments:write
- description: Refresh tokens (refresh_token grant is listed by the authorization server).
  flows: []
  scope: offline_access
slug: easydiagram-io-scopes
source_filename: easydiagram-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.easydiagram.io/.well-known/oauth-protected-resource (scopes_supported, HTTP 200); https://app.easydiagram.io/.well-known/oauth-authorization-server (HTTP 200); WWW-Authenticate challenge\n  on POST https://app.easydiagram.io/mcp (401)\nname: EasyDiagram OAuth scopes\ndocs: https://docs.easydiagram.io/integrations/mcp/\nscopes:\n- name: diagrams:read\n  description: Read diagrams (scope advertised by the MCP protected resource; read-only connections cannot save diagram changes per the troubleshooting docs).\n- name: diagrams:write\n  description: 'Create and update diagrams. create_diagram states \"The token needs diagrams:write\"; docs: \"Writing diagrams requires write permission.\"'\n- name: comments:write\n  description: Write review comments (scope name as advertised; the docs do not describe it further).\n- name: offline_access\n  description: Refresh tokens (refresh_token grant is listed by the authorization\
  \ server).\n"
source_yaml_url: https://artifacts.apis.io/easydiagram-io/scopes/easydiagram-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Diagramming
- Architecture Diagrams
- MCP
- AI Agents
- Diagrams as Code
- Developer Tools
- Collaboration
token_bound: false
token_urls: []
---
