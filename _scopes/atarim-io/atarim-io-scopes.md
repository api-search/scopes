---
authorization_urls: []
description: ''
docs: https://atarim.io/help/integrations/atarim-mcp-connecting-claude-codex-and-other-coding-agents/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Atarim Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Atarim publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Atarim API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Atarim
provider_slug: atarim-io
schemes: []
scope_count: 1
scope_names:
- mcp:use
scopes:
- description: Access to the Atarim MCP server; the connection acts as the signed-in user across every workspace and site that user can access.
  flows: []
  scope: mcp:use
slug: atarim-io-scopes
source_filename: atarim-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.atarim.io/.well-known/oauth-authorization-server\ndocs: https://atarim.io/help/integrations/atarim-mcp-connecting-claude-codex-and-other-coding-agents/\nscopes:\n- name: mcp:use\n  description: Access to the Atarim MCP server; the connection acts as the signed-in user across every workspace\n    and site that user can access.\n  source: scopes_supported in https://api.atarim.io/.well-known/oauth-authorization-server and oauth-protected-resource/v1/mcp\n"
source_yaml_url: https://artifacts.apis.io/atarim-io/scopes/atarim-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Agents
- MCP
- WordPress
- Web Agencies
- Client Feedback
- Webhook
- Website Management
token_bound: false
token_urls: []
---
