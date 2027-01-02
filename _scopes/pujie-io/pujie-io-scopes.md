---
authorization_urls: []
description: ''
docs: https://pujie.io/documentation/settings/agent-permissions
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Pujie Watch Faces Scopes
name_suffix: OAuth Scopes
note: Finer-grained control isn't done with OAuth scopes. It happens in the Pujie app, which sorts assistant actions into ten kinds, each set to Ask, Always allow or Deny (see docs). Those are app permissions, not OAuth scopes.
oauth_evidence: true
overview: 'Pujie Watch Faces publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pujie Watch Faces API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pujie Watch Faces
provider_slug: pujie-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: The single OAuth scope advertised by the Pujie MCP server (scopes_supported in both the protected-resource and authorization-server metadata, and scope="mcp" in the 401 challenge).
  flows: []
  scope: mcp
slug: pujie-io-scopes
source_filename: pujie-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.pujie.io/.well-known/oauth-protected-resource/mcp\ndocs: https://pujie.io/documentation/settings/agent-permissions\nscopes:\n- name: mcp\n  description: The single OAuth scope advertised by the Pujie MCP server (scopes_supported in both the protected-resource and authorization-server metadata, and scope=\"mcp\" in the 401 challenge).\nnote: Finer-grained control isn't done with OAuth scopes. It happens in the Pujie app, which sorts assistant actions into ten kinds, each set to Ask, Always allow or Deny (see docs). Those are app permissions, not OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/pujie-io/scopes/pujie-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Wear OS
- Watch Faces
- Android
- Smart Watches
- Design Tools
- AI Assistant
- MCP
token_bound: false
token_urls: []
---
