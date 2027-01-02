---
authorization_urls: []
description: ''
docs: https://help.coachiq.io/settings/connections
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: CoachIQ Scopes
name_suffix: OAuth Scopes
note: Scopes read from the MCP server's RFC 9728 protected-resource metadata (GET 200, 2026-12-24). The docs describe the same split as a "Read only" vs "Can make changes" connection chosen on the CoachIQ approval page; they do not name the scope strings. No OpenAPI exists to derive from.
oauth_evidence: true
overview: 'CoachIQ publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CoachIQ API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CoachIQ
provider_slug: coachiq-io
schemes: []
scope_count: 2
scope_names:
- coachiq:mcp:read
- coachiq:mcp:write
scopes:
- description: Read-only MCP connection - the assistant can look things up across the business and draft (docs, "Read only").
  flows: []
  scope: coachiq:mcp:read
- description: Supported changes in the group, each approved by the user before it runs (docs, "Can make changes" - granted by ticking "I allow this assistant to make supported changes in this group").
  flows: []
  scope: coachiq:mcp:write
slug: coachiq-io-scopes
source_filename: coachiq-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.coachiq.io/.well-known/oauth-protected-resource\ndocs: https://help.coachiq.io/settings/connections\nnote: Scopes read from the MCP server's RFC 9728 protected-resource metadata (GET 200, 2026-12-24). The docs describe the same split as a \"Read only\" vs \"Can make changes\" connection chosen on the CoachIQ approval page; they do not name the scope strings. No OpenAPI exists to derive from.\nscopes:\n- name: coachiq:mcp:read\n  description: Read-only MCP connection - the assistant can look things up across the business and draft (docs, \"Read only\").\n  applies_to: https://mcp.coachiq.io/mcp\n- name: coachiq:mcp:write\n  description: Supported changes in the group, each approved by the user before it runs (docs, \"Can make changes\" - granted by ticking \"I allow this assistant to make supported changes in this group\").\n  applies_to: https://mcp.coachiq.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/coachiq-io/scopes/coachiq-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Sports
- Coaching
- Scheduling
- Payments
- Membership
- CRM
- Webhook
- MCP
- Software-as-a-Service
token_bound: false
token_urls: []
---
