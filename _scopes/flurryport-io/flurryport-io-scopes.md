---
api_specs:
- filename: flurryport-io-openapi-generated.yml
  format: yaml
  label: FlurryPORT REST API
  slug: flurryport-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flurryport-io/openapi/_ae-authored/flurryport-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://flurryport.io/recipes/permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: FlurryPORT Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'FlurryPORT publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the FlurryPORT API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FlurryPORT
provider_slug: flurryport-io
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- locker:write
scopes:
- description: Behaves like a read-only, PII-masked personal access token - inspect captures, read rooms, no server-side replay and no changes.
  flows: []
  scope: mcp:read
- description: Behaves like a read-write token - deliver to registered targets, act in rooms, wire pipes.
  flows: []
  scope: mcp:write
- description: The one scope of the Locker API (OAuth 2.1 with PKCE, public client).
  flows: []
  scope: locker:write
slug: flurryport-io-scopes
source_filename: flurryport-io-scopes.yml
source_heading: OAuth Scopes
source_url: https://flurryport.io/docs/cli
source_yaml: "name: FlurryPORT OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://flurryport.io/docs/cli\ndocs: https://flurryport.io/recipes/permissions\nsources:\n- https://flurryport.io/docs/cli\n- https://mcp.flurryport.io/.well-known/oauth-protected-resource\n- https://flurryport.io/docs/rest-api\n- https://flurryport.io/docs/locker\nscopes:\n- name: mcp:read\n  default: true\n  description: Behaves like a read-only, PII-masked personal access token - inspect captures, read rooms, no server-side replay and no changes.\n- name: mcp:write\n  description: Behaves like a read-write token - deliver to registered targets, act in rooms, wire pipes.\n- name: locker:write\n  description: The one scope of the Locker API (OAuth 2.1 with PKCE, public client).\n  source: https://flurryport.io/docs/locker\ntoken_settings:\n- name: read-only\n  default: true\n  description: Inspect and forward to your own machine only. No server-side replays, no changes. Enforced by the server.\n\
  - name: redact PII\n  default: true\n  description: Capture reads come back with emails, cards, SSNs, phones and IPs masked, best effort.\n"
source_yaml_url: https://artifacts.apis.io/flurryport-io/scopes/flurryport-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Webhook
- Webhook Replay
- Developer Tools
- MCP
- AI Agents
- Audit Trail
- Automation
token_bound: false
token_urls: []
---
