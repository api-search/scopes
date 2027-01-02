---
authorization_urls: []
description: ''
docs: https://howzi.ai/developers/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Howzi Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Howzi publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Howzi API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Howzi
provider_slug: howzi-ai
schemes: []
scope_count: 1
scope_names:
- mcp.read
scopes:
- description: Requested Howzi scope for every MCP endpoint (GA4, GSC, Google Ads, Meta Ads, All services); scopes_supported in the authorization-server and protected-resource metadata.
  flows: []
  scope: mcp.read
slug: howzi-ai-scopes
source_filename: howzi-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://howzi.ai/developers/mcp\n- https://mcp.howzi.ai/.well-known/oauth-authorization-server\ndocs: https://howzi.ai/developers/mcp\nscopes:\n- name: mcp.read\n  description: Requested Howzi scope for every MCP endpoint (GA4, GSC, Google Ads, Meta Ads, All services); scopes_supported in the authorization-server and protected-resource metadata.\n  evidence: https://mcp.howzi.ai/.well-known/oauth-authorization-server\nupstream_scopes:\n  note: Scopes Howzi itself requests from data sources (per its privacy policy), not scopes a Howzi client requests.\n  source: https://howzi.ai/privacy\n  scopes:\n  - https://www.googleapis.com/auth/analytics.readonly\n  - https://www.googleapis.com/auth/webmasters.readonly\n  - https://www.googleapis.com/auth/adwords\n  - ads_read\n"
source_yaml_url: https://artifacts.apis.io/howzi-ai/scopes/howzi-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- Marketing Analytics
- Google Analytics
- MCP
- Advertising
- SEO
- AI Assistant
- Dashboards
token_bound: false
token_urls: []
---
