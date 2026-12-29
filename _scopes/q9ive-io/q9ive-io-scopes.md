---
authorization_urls: []
description: ''
docs: https://www.q9ive.io/claude.html
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Q9ive Scopes
name_suffix: OAuth Scopes
note: Scopes advertised in scopes_supported of the OAuth authorization-server and protected-resource metadata for the Q9ive MCP server. No REST API or OpenAPI exists.
oauth_evidence: true
overview: 'Q9ive publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Q9ive API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Q9ive
provider_slug: q9ive-io
schemes: []
scope_count: 1
scope_names:
- checkup:read
scopes:
- description: Advertised scope for the Q9ive MCP server's OAuth-protected tools; per the Claude guide it gates run_chatgpt_ads_checkup, which reads campaign-level aggregated ChatGPT Ads data, emails a detailed report and uses one check-up.
  flows: []
  scope: checkup:read
slug: q9ive-io-scopes
source_filename: q9ive-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.q9ive.io/.well-known/oauth-authorization-server\ndocs: https://www.q9ive.io/claude.html\nname: Q9ive OAuth scopes\nnote: Scopes advertised in scopes_supported of the OAuth authorization-server and protected-resource metadata for the Q9ive MCP server. No REST API or OpenAPI exists.\nscopes:\n- name: checkup:read\n  description: Advertised scope for the Q9ive MCP server's OAuth-protected tools; per the Claude guide it gates run_chatgpt_ads_checkup, which reads campaign-level aggregated ChatGPT Ads data, emails a detailed report and uses one check-up.\n  resources:\n  - https://mcp.q9ive.io/mcp\n  - https://mcp.q9ive.io/mcp-auth\n"
source_yaml_url: https://artifacts.apis.io/q9ive-io/scopes/q9ive-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Performance Marketing
- Marketing Analytics
- E-Commerce
- Advertising
- Ad Measurement
- Attribution
- MCP
token_bound: false
token_urls: []
---
