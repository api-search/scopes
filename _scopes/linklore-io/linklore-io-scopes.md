---
authorization_urls: []
description: ''
docs: https://linklore.io/connect/web/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: LinkLore Scopes
name_suffix: OAuth Scopes
note: Scopes read from the authorization server metadata served anonymously by api.linklore.io for the remote MCP endpoint.
oauth_evidence: true
overview: 'LinkLore publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LinkLore API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LinkLore
provider_slug: linklore-io
schemes: []
scope_count: 2
scope_names:
- lore:read
- lore:write
scopes:
- description: Read lore/doc entries (as advertised in scopes_supported; no per-scope description is published)
  flows: []
  scope: lore:read
- description: Write lore/doc entries (as advertised in scopes_supported; no per-scope description is published)
  flows: []
  scope: lore:write
slug: linklore-io-scopes
source_filename: linklore-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://api.linklore.io/.well-known/oauth-authorization-server\n- https://api.linklore.io/.well-known/oauth-protected-resource/mcp\ndocs: https://linklore.io/connect/web/\nscopes:\n- name: lore:read\n  description: Read lore/doc entries (as advertised in scopes_supported; no per-scope description is published)\n- name: lore:write\n  description: Write lore/doc entries (as advertised in scopes_supported; no per-scope description is published)\nnote: Scopes read from the authorization server metadata served anonymously by api.linklore.io for the remote MCP endpoint.\n"
source_yaml_url: https://artifacts.apis.io/linklore-io/scopes/linklore-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- MCP
- AI Agents
- Developer Tools
- Knowledge Management
- Memory
- Coding Agents
token_bound: false
token_urls: []
---
