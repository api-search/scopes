---
authorization_urls: []
description: ''
docs: https://www.showrunnerstudio.com/.well-known/oauth-protected-resource
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Showrunner Scopes
name_suffix: OAuth Scopes
note: Scope names are published in scopes_supported of both the authorization-server metadata and the protected-resource metadata for the Showrunner MCP resource. No prose descriptions are published; none are invented here.
oauth_evidence: true
overview: 'Showrunner publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Showrunner API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Showrunner
provider_slug: showrunnerstudio-com
schemes: []
scope_count: 5
scope_names:
- shows:read
- assets:read
- episodes:write
- video-clips:write
- episodes:publish
scopes:
- description: ''
  flows: []
  scope: shows:read
- description: ''
  flows: []
  scope: assets:read
- description: ''
  flows: []
  scope: episodes:write
- description: ''
  flows: []
  scope: video-clips:write
- description: ''
  flows: []
  scope: episodes:publish
slug: showrunnerstudio-com-scopes
source_filename: showrunnerstudio-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://www.showrunnerstudio.com/.well-known/oauth-authorization-server\ndocs: https://www.showrunnerstudio.com/.well-known/oauth-protected-resource\nnote: Scope names are published in scopes_supported of both the authorization-server metadata and the protected-resource metadata for the Showrunner MCP resource. No prose descriptions are published; none are invented here.\nscopes:\n- name: shows:read\n  resource: https://www.showrunnerstudio.com/api/mcp\n- name: assets:read\n  resource: https://www.showrunnerstudio.com/api/mcp\n- name: episodes:write\n  resource: https://www.showrunnerstudio.com/api/mcp\n- name: video-clips:write\n  resource: https://www.showrunnerstudio.com/api/mcp\n- name: episodes:publish\n  resource: https://www.showrunnerstudio.com/api/mcp\n"
source_yaml_url: https://artifacts.apis.io/showrunnerstudio-com/scopes/showrunnerstudio-com-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Artificial Intelligence
- Entertainment
- Video
- Generative AI
- Storytelling
- MCP
token_bound: false
token_urls: []
---
