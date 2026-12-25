---
authorization_urls: []
description: ''
docs: https://www.justroadmap.io/developers
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: JustRoadmap Scopes
name_suffix: OAuth Scopes
note: Scopes advertised by the MCP OAuth protected-resource document (RFC 9728), fetched with GET (HTTP 200). The REST API v1 uses Clerk session tokens and documents no scopes; per-workspace grants (no access / read only / read and change) are chosen at sign-in.
oauth_evidence: true
overview: 'JustRoadmap publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the JustRoadmap API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: JustRoadmap
provider_slug: justroadmap-io
schemes: []
scope_count: 2
scope_names:
- roadmaps:read
- roadmaps:write
scopes:
- description: Read roadmaps (MCP read tools).
  flows: []
  scope: roadmaps:read
- description: Change roadmaps (MCP change tools), within the user's own role.
  flows: []
  scope: roadmaps:write
slug: justroadmap-io-scopes
source_filename: justroadmap-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://www.justroadmap.io/.well-known/oauth-protected-resource\ndocs: https://www.justroadmap.io/developers\nnote: Scopes advertised by the MCP OAuth protected-resource document (RFC 9728), fetched with GET (HTTP 200). The REST API\n  v1 uses Clerk session tokens and documents no scopes; per-workspace grants (no access / read only / read and change) are\n  chosen at sign-in.\nscopes:\n- name: roadmaps:read\n  description: Read roadmaps (MCP read tools).\n  applies_to: mcp\n- name: roadmaps:write\n  description: Change roadmaps (MCP change tools), within the user's own role.\n  applies_to: mcp\n"
source_yaml_url: https://artifacts.apis.io/justroadmap-io/scopes/justroadmap-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Roadmaps
- Product Management
- Project Planning
- Timelines
- MCP
- Productivity
token_bound: false
token_urls: []
---
