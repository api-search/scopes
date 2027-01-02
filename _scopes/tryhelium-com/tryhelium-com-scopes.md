---
api_specs:
- filename: tryhelium-com-openapi-generated.yml
  format: yaml
  label: Helium Data Access API
  slug: data-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryhelium-com/openapi/_ae-authored/tryhelium-com-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.tryhelium.com/ai-tools/mcp#permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Helium Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Helium publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Helium API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Helium
provider_slug: tryhelium-com
schemes: []
scope_count: 6
scope_names:
- read:whoami
- org:read
- paywalls:read
- paywalls:write
- workflows:read
- experiments:read
scopes:
- description: Listed in scopes_supported of the protected-resource metadata; not described on the docs page.
  flows: []
  scope: read:whoami
- description: Who you are, which organization is connected, and SDK diagnostic report explanations
  flows: []
  scope: org:read
- description: Paywalls, versions, source code, previews, publish history, templates, version settings and Product Buckets
  flows: []
  scope: paywalls:read
- description: Creating paywalls, uploading assets, and editing and saving paywall drafts
  flows: []
  scope: paywalls:write
- description: Workflows, triggers and targeting
  flows: []
  scope: workflows:read
- description: Experiments and their variants
  flows: []
  scope: experiments:read
slug: tryhelium-com-scopes
source_filename: tryhelium-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://app.tryhelium.com/.well-known/oauth-protected-resource\n- https://app.tryhelium.com/.well-known/oauth-authorization-server\n- https://docs.tryhelium.com/ai-tools/mcp#permissions\ndocs: https://docs.tryhelium.com/ai-tools/mcp#permissions\napplies_to: Helium MCP Server (https://app.tryhelium.com/api/mcp)\nscopes:\n- name: read:whoami\n  description: Listed in scopes_supported of the protected-resource metadata; not described on the docs page.\n- name: org:read\n  description: Who you are, which organization is connected, and SDK diagnostic report explanations\n- name: paywalls:read\n  description: Paywalls, versions, source code, previews, publish history, templates, version settings and Product Buckets\n- name: paywalls:write\n  description: Creating paywalls, uploading assets, and editing and saving paywall drafts\n- name: workflows:read\n  description: Workflows, triggers and targeting\n- name: experiments:read\n\
  \  description: Experiments and their variants\n"
source_yaml_url: https://artifacts.apis.io/tryhelium-com/scopes/tryhelium-com-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Paywalls
- Mobile App
- Subscription
- A/B Testing
- App Monetization
- In-App Purchases
- MCP
- SDK
token_bound: false
token_urls: []
---
