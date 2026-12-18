---
authorization_urls: []
description: ''
docs: https://www.hudson-labs.com/blog/mcp-in-claude
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hudson Labs Scopes
name_suffix: OAuth Scopes
note: Scopes are listed in scopes_supported of both the protected-resource metadata and the authorization-server metadata; the provider publishes no descriptions, so descriptions below are limited to what the names and the MCP page establish.
oauth_evidence: true
overview: 'Hudson Labs publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hudson Labs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hudson Labs
provider_slug: hudson-labs-formerly-bedrock-ai
schemes: []
scope_count: 2
scope_names:
- mcp
- offline_access
scopes:
- description: Access to the Hudson Labs Co-Analyst MCP server at https://platform.hudson-labs.com/api/mcp (no further description published).
  flows: []
  scope: mcp
- description: Standard OAuth/OIDC scope requesting a refresh token (refresh_token is a supported grant).
  flows: []
  scope: offline_access
slug: hudson-labs-formerly-bedrock-ai-scopes
source_filename: hudson-labs-formerly-bedrock-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://platform.hudson-labs.com/.well-known/oauth-protected-resource\ndocs: https://www.hudson-labs.com/blog/mcp-in-claude\nnote: Scopes are listed in scopes_supported of both the protected-resource metadata and the authorization-server metadata; the provider publishes no descriptions, so descriptions below are limited to what the names and the MCP page establish.\nscopes:\n- name: mcp\n  description: Access to the Hudson Labs Co-Analyst MCP server at https://platform.hudson-labs.com/api/mcp (no further description published).\n- name: offline_access\n  description: Standard OAuth/OIDC scope requesting a refresh token (refresh_token is a supported grant).\n"
source_yaml_url: https://artifacts.apis.io/hudson-labs-formerly-bedrock-ai/scopes/hudson-labs-formerly-bedrock-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Artificial Intelligence
- Financial Research
- Equity Research
- SEC Filings
- Investment Analysis
- Fintech
token_bound: false
token_urls: []
---
