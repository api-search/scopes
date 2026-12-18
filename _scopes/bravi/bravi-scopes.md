---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Bravi Scopes
name_suffix: OAuth Scopes
note: No scopes reference page is published; names are from the provider's own RFC 9728 / RFC 8414 discovery documents.
oauth_evidence: true
overview: 'Bravi publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Bravi API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bravi
provider_slug: bravi
schemes: []
scope_count: 5
scope_names:
- bravi:mcp
- bravi:mcp:read
- bravi:mcp:write
- offline_access
- openid
scopes:
- description: Listed in scopes_supported of the MCP server's protected-resource metadata; no description is published.
  flows: []
  scope: bravi:mcp
- description: Listed in scopes_supported of the MCP server's protected-resource metadata; no description is published.
  flows: []
  scope: bravi:mcp:read
- description: Listed in scopes_supported of the MCP server's protected-resource metadata; no description is published.
  flows: []
  scope: bravi:mcp:write
- description: Listed only in the authorization server metadata (eu.pro.bravi.app/api/mcp-oauth/.well-known/oauth-authorization-server); standard OIDC scope for refresh tokens.
  flows: []
  scope: offline_access
- description: Listed only in the authorization server metadata; standard OIDC scope.
  flows: []
  scope: openid
slug: bravi-scopes
source_filename: bravi-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: https://eu.pro.bravi.app/.well-known/oauth-protected-resource/api/mcp\nscopes:\n- name: bravi:mcp\n  description: Listed in scopes_supported of the MCP server's protected-resource metadata; no description is published.\n- name: bravi:mcp:read\n  description: Listed in scopes_supported of the MCP server's protected-resource metadata; no description is published.\n- name: bravi:mcp:write\n  description: Listed in scopes_supported of the MCP server's protected-resource metadata; no description is published.\n- name: offline_access\n  description: Listed only in the authorization server metadata (eu.pro.bravi.app/api/mcp-oauth/.well-known/oauth-authorization-server); standard OIDC scope for refresh tokens.\n- name: openid\n  description: Listed only in the authorization server metadata; standard OIDC scope.\nnote: No scopes reference page is published; names are from the provider's own RFC 9728 / RFC 8414 discovery documents.\n"
source_yaml_url: https://artifacts.apis.io/bravi/scopes/bravi-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Artificial Intelligence
- Manufacturing
- Sales Enablement
- Quoting
- Product Information
- Knowledge Management
- B2B
token_bound: false
token_urls: []
---
