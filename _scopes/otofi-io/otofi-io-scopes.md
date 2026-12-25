---
authorization_urls: []
description: ''
docs: https://www.otofi.io/manual/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Otofi Scopes
name_suffix: OAuth Scopes
note: The in-app manual describes a read-only, leads:read-only MCP server, while the public MCP page (https://www.otofi.io/integrations/mcp/) now lists 14 tools including write tools (playbooks, knowledge, contact lists, queues). No scope for those write tools is published; the protected-resource metadata at /.well-known/oauth-protected-resource/mcp lists no scopes_supported, and the authorization-server metadata lists none either.
oauth_evidence: true
overview: 'Otofi publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Otofi API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Otofi
provider_slug: otofi-io
schemes: []
scope_count: 1
scope_names:
- leads:read
scopes:
- description: Read the organization's AI-call sales leads through the MCP server. The manual states "Tokens must carry the leads:read scope and a resource claim matching the MCP URL" and "The token only grants leads:read."
  flows: []
  scope: leads:read
slug: otofi-io-scopes
source_filename: otofi-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Otofi OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.otofi.io/manual/\ndocs: https://www.otofi.io/manual/\nscopes:\n- name: leads:read\n  description: Read the organization's AI-call sales leads through the MCP server. The manual states \"Tokens must carry the leads:read scope and a resource claim matching the MCP URL\" and \"The token only grants leads:read.\"\n  applies_to: https://api.otofi.io/mcp\nnote: The in-app manual describes a read-only, leads:read-only MCP server, while the public MCP page (https://www.otofi.io/integrations/mcp/) now lists 14 tools including write tools (playbooks, knowledge, contact lists, queues). No scope for those write tools is published; the protected-resource metadata at /.well-known/oauth-protected-resource/mcp lists no scopes_supported, and the authorization-server metadata lists none either.\n"
source_yaml_url: https://artifacts.apis.io/otofi-io/scopes/otofi-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Voice Agents
- Phone System
- Contact Center
- CRM
- Call Intelligence
- MCP
- Small Business
token_bound: false
token_urls: []
---
