---
authorization_urls: []
description: ''
docs: https://gizmoanalytics.io/en/mcp-analytics
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Gizmo Analytics Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Gizmo Analytics publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Gizmo Analytics API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Gizmo Analytics
provider_slug: gizmoanalytics-io
schemes: []
scope_count: 2
scope_names:
- analytics:read
- analytics:write
scopes:
- description: 'Read workspace analytics (declared in scopes_supported; docs consent screen: "read your analytics").'
  flows: []
  scope: analytics:read
- description: 'Write workspace state such as sites, goals, funnels and tags (declared in scopes_supported; docs consent screen: "set up sites").'
  flows: []
  scope: analytics:write
slug: gizmoanalytics-io-scopes
source_filename: gizmoanalytics-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://gizmoanalytics.io/.well-known/oauth-protected-resource\n- https://gizmoanalytics.io/.well-known/oauth-authorization-server\ndocs: https://gizmoanalytics.io/en/mcp-analytics\nscopes:\n- name: analytics:read\n  description: 'Read workspace analytics (declared in scopes_supported; docs consent screen: \"read your analytics\").'\n- name: analytics:write\n  description: 'Write workspace state such as sites, goals, funnels and tags (declared in scopes_supported; docs consent screen: \"set up sites\").'\n"
source_yaml_url: https://artifacts.apis.io/gizmoanalytics-io/scopes/gizmoanalytics-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Analytics
- Web Analytics
- Privacy
- Cookieless
- MCP
- AI Agents
- Google Analytics Alternative
token_bound: false
token_urls: []
---
