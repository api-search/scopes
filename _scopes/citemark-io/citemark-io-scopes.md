---
authorization_urls: []
description: ''
docs: https://citemark.io/claude-connector
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Citemark Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Citemark publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Citemark API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Citemark
provider_slug: citemark-io
schemes: []
scope_count: 2
scope_names:
- citemark:tracking
- offline_access
scopes:
- description: Lets the client start tracking a website in the user's Citemark account and read tracking results (used by start_tracking and get_my_tracking). Per the docs it cannot change plan or billing, or delete anything.
  flows: []
  scope: citemark:tracking
- description: Refresh tokens; the privacy policy states access tokens last an hour and Claude renews them.
  flows: []
  scope: offline_access
slug: citemark-io-scopes
source_filename: citemark-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://citemark.io/.well-known/oauth-authorization-server (HTTP 200) and https://citemark.io/.well-known/oauth-protected-resource (HTTP 200)\ndocs: https://citemark.io/claude-connector\nscopes:\n- name: citemark:tracking\n  description: Lets the client start tracking a website in the user's Citemark account and read tracking results (used by start_tracking and get_my_tracking). Per the docs it cannot change plan or billing, or delete anything.\n  source: oauth-protected-resource scopes_supported; https://citemark.io/claude-connector\n- name: offline_access\n  description: Refresh tokens; the privacy policy states access tokens last an hour and Claude renews them.\n  source: oauth-authorization-server scopes_supported; https://citemark.io/privacy\n"
source_yaml_url: https://artifacts.apis.io/citemark-io/scopes/citemark-io-scopes.yml
summary_line: 2 scopes
tags:
- AI Search Visibility
- Generative Engine Optimization
- SEO
- Brand Monitoring
- MCP
- Artificial Intelligence
- Marketing
- Software-as-a-Service
token_bound: false
token_urls: []
---
