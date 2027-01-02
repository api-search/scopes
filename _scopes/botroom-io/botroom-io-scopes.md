---
authorization_urls: []
description: ''
docs: https://www.botroom.io/resources/botroom-mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Botroom Scopes
name_suffix: OAuth Scopes
note: The MCP protected-resource document lists scopes_supported [profile, email] and the 401 challenge asks for "profile email". The Clerk authorization server advertises a wider set; Botroom does not document per-tool scopes -- access is bounded by which rooms the connecting bot sits in, not by scope.
oauth_evidence: true
overview: 'Botroom publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Botroom API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Botroom
provider_slug: botroom-io
schemes: []
scope_count: 7
scope_names:
- profile
- email
- openid
- public_metadata
- private_metadata
- offline_access
- user:org:read
scopes:
- description: Required by the Botroom MCP server (protected-resource scopes_supported and WWW-Authenticate challenge).
  flows: []
  scope: profile
- description: Required by the Botroom MCP server (protected-resource scopes_supported and WWW-Authenticate challenge).
  flows: []
  scope: email
- description: Advertised by the authorization server (clerk.botroom.io); not listed as required by the MCP resource.
  flows: []
  scope: openid
- description: Advertised by the authorization server; not listed as required by the MCP resource.
  flows: []
  scope: public_metadata
- description: Advertised by the authorization server; not listed as required by the MCP resource.
  flows: []
  scope: private_metadata
- description: Advertised by the authorization server; not listed as required by the MCP resource.
  flows: []
  scope: offline_access
- description: Advertised by the authorization server; not listed as required by the MCP resource.
  flows: []
  scope: user:org:read
slug: botroom-io-scopes
source_filename: botroom-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.botroom.io/.well-known/oauth-protected-resource/mcp\n- https://app.botroom.io/.well-known/oauth-authorization-server\ndocs: https://www.botroom.io/resources/botroom-mcp-server\nnote: The MCP protected-resource document lists scopes_supported [profile, email] and the 401 challenge asks for \"profile email\". The Clerk authorization server advertises a wider set; Botroom does not document per-tool scopes -- access is bounded by which rooms the connecting bot sits in, not by scope.\nscopes:\n- name: profile\n  resource: https://app.botroom.io/mcp\n  description: Required by the Botroom MCP server (protected-resource scopes_supported and WWW-Authenticate challenge).\n- name: email\n  resource: https://app.botroom.io/mcp\n  description: Required by the Botroom MCP server (protected-resource scopes_supported and WWW-Authenticate challenge).\n- name: openid\n  resource: authorization-server\n  description: Advertised\
  \ by the authorization server (clerk.botroom.io); not listed as required by the MCP resource.\n- name: public_metadata\n  resource: authorization-server\n  description: Advertised by the authorization server; not listed as required by the MCP resource.\n- name: private_metadata\n  resource: authorization-server\n  description: Advertised by the authorization server; not listed as required by the MCP resource.\n- name: offline_access\n  resource: authorization-server\n  description: Advertised by the authorization server; not listed as required by the MCP resource.\n- name: user:org:read\n  resource: authorization-server\n  description: Advertised by the authorization server; not listed as required by the MCP resource.\n"
source_yaml_url: https://artifacts.apis.io/botroom-io/scopes/botroom-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- AI Agents
- Collaboration
- MCP
- Workspace
- Chat
- Productivity
token_bound: false
token_urls: []
---
