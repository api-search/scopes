---
authorization_urls: []
description: ''
docs: https://www.actimate.io/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Actimate Scopes
name_suffix: OAuth Scopes
note: The authorization server additionally lists public_metadata, private_metadata and offline_access, which are Clerk-level scopes not named by the MCP resource. Read vs write access for the CLI is chosen by login profile (default read+write, --profile read-only), not by a published scope name.
oauth_evidence: true
overview: 'Actimate publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Actimate API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Actimate
provider_slug: actimateai-io
schemes: []
scope_count: 3
scope_names:
- openid
- profile
- email
scopes:
- description: OpenID Connect sign-in (advertised in the MCP protected-resource metadata scopes_supported).
  flows: []
  scope: openid
- description: Basic profile claims (advertised in the MCP protected-resource metadata scopes_supported).
  flows: []
  scope: profile
- description: Email claim (advertised in the MCP protected-resource metadata scopes_supported).
  flows: []
  scope: email
slug: actimateai-io-scopes
source_filename: actimateai-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.actimateai.io/.well-known/oauth-protected-resource/mcp\n- https://app.actimateai.io/.well-known/oauth-authorization-server\ndocs: https://www.actimate.io/developers\nscopes:\n- name: openid\n  resource: https://app.actimateai.io/mcp\n  description: OpenID Connect sign-in (advertised in the MCP protected-resource metadata scopes_supported).\n- name: profile\n  resource: https://app.actimateai.io/mcp\n  description: Basic profile claims (advertised in the MCP protected-resource metadata scopes_supported).\n- name: email\n  resource: https://app.actimateai.io/mcp\n  description: Email claim (advertised in the MCP protected-resource metadata scopes_supported).\nnote: \"The authorization server additionally lists public_metadata, private_metadata and offline_access, which are Clerk-level scopes not named by the MCP resource. Read vs write access for the CLI is chosen by login profile (default read+write, --profile\
  \ read-only), not by a published scope name.\"\n"
source_yaml_url: https://artifacts.apis.io/actimateai-io/scopes/actimateai-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Productivity
- ADHD
- Habit Tracking
- Task Management
- MCP
- Artificial Intelligence
- CLI
token_bound: false
token_urls: []
---
