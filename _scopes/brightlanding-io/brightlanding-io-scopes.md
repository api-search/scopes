---
authorization_urls: []
description: ''
docs: https://brightlanding.io/fr/produit/mcp-api/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: BrightLanding Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'BrightLanding publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BrightLanding API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BrightLanding
provider_slug: brightlanding-io
schemes: []
scope_count: 3
scope_names:
- read
- write
- offline_access
scopes:
- description: Read figures, AI answers, actions, targets and competitors (per PRM scopes_supported).
  flows: []
  scope: read
- description: 'Modify statuses, add/update prompts and competitors, run a Discovery, check a page (the docs: "Avec le droit de modifier"). No tool deletes.'
  flows: []
  scope: write
- description: Refresh token (30-day rotating refresh per the security page).
  flows: []
  scope: offline_access
slug: brightlanding-io-scopes
source_filename: brightlanding-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://app.brightlanding.io/.well-known/oauth-protected-resource\ndocs: https://brightlanding.io/fr/produit/mcp-api/\nscopes:\n- name: read\n  description: Read figures, AI answers, actions, targets and competitors (per PRM scopes_supported).\n- name: write\n  description: 'Modify statuses, add/update prompts and competitors, run a Discovery, check a page (the docs: \"Avec le droit de modifier\"). No tool deletes.'\n- name: offline_access\n  description: Refresh token (30-day rotating refresh per the security page).\n"
source_yaml_url: https://artifacts.apis.io/brightlanding-io/scopes/brightlanding-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Generative Engine Optimization
- AI Visibility
- SEO
- Marketing Analytics
- MCP
- Brand Monitoring
- France
token_bound: false
token_urls: []
---
