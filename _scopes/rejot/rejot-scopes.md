---
authorization_urls: []
description: ''
docs: https://leyway.com/en/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ReJot Scopes
name_suffix: OAuth Scopes
note: Leyway's product "Scopes" (personal workspace, organizations, projects; https://leyway.com/en/docs/scopes) are permission boundaries inside the workspace, not OAuth scopes; an MCP client acts with the signed-in user's permissions in each.
oauth_evidence: true
overview: 'ReJot publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ReJot API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ReJot
provider_slug: rejot
schemes: []
scope_count: 5
scope_names:
- mcp
- offline_access
- openid
- profile
- email
scopes:
- description: Access to the Leyway MCP server (scopes_supported in the protected resource metadata; requested in the WWW-Authenticate challenge).
  flows: []
  scope: mcp
- description: Refresh tokens (requested with mcp in the MCP server's WWW-Authenticate challenge).
  flows: []
  scope: offline_access
- description: OpenID Connect sign-in (authorization server scopes_supported).
  flows: []
  scope: openid
- description: Profile claims (authorization server scopes_supported).
  flows: []
  scope: profile
- description: Email claim (authorization server scopes_supported).
  flows: []
  scope: email
slug: rejot-scopes
source_filename: rejot-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://leyway.com/.well-known/oauth-authorization-server\ndocs: https://leyway.com/en/docs/mcp\nscopes:\n- name: mcp\n  description: Access to the Leyway MCP server (scopes_supported in the protected resource metadata; requested in the WWW-Authenticate challenge).\n- name: offline_access\n  description: Refresh tokens (requested with mcp in the MCP server's WWW-Authenticate challenge).\n- name: openid\n  description: OpenID Connect sign-in (authorization server scopes_supported).\n- name: profile\n  description: Profile claims (authorization server scopes_supported).\n- name: email\n  description: Email claim (authorization server scopes_supported).\nnote: Leyway's product \"Scopes\" (personal workspace, organizations, projects; https://leyway.com/en/docs/scopes) are\n  permission boundaries inside the workspace, not OAuth scopes; an MCP client acts with the signed-in user's\n  permissions in each.\n"
source_yaml_url: https://artifacts.apis.io/rejot/scopes/rejot-scopes.yml
summary_line: 5 scopes
tags:
- Company
- AI Agents
- Automation
- Workflows
- MCP
- Developer Tools
- Database Replication
token_bound: false
token_urls: []
---
