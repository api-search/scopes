---
api_specs:
- filename: lazybit-ai-openapi-generated.yml
  format: yaml
  label: LazyBit Docs Search API
  slug: lazybit-docs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lazybit-ai/openapi/_ae-authored/lazybit-ai-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://lazybit.ai/developers/security
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: LazyBit Scopes
name_suffix: OAuth Scopes
note: Scope names verbatim from the served protected-resource and authorization-server metadata; descriptions map them to the permissions listed on https://lazybit.ai/developers/security where that page describes them.
oauth_evidence: true
overview: 'LazyBit publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LazyBit API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LazyBit
provider_slug: lazybit-ai
schemes: []
scope_count: 9
scope_names:
- setup
- plan:read
- agent:configure
- translate:configure
- analytics:read
- conversations:read
- bookings:read
- openid
- email
scopes:
- description: 'Set up a site: add it, install tags, verify the domain, switch products on. Always included when a connection is approved (developers/security: "Setting up your site and seeing your plan are always included").'
  flows: []
  scope: setup
- description: See the account plan. Always included.
  flows: []
  scope: plan:read
- description: Change the AI agent's settings; can be unticked at approval.
  flows: []
  scope: agent:configure
- description: Change Translate's settings; can be unticked at approval.
  flows: []
  scope: translate:configure
- description: See usage and what visitors ask about; can be unticked at approval.
  flows: []
  scope: analytics:read
- description: Advertised in scopes_supported; the security page states a connected assistant cannot read visitors' conversations, so its grant is not documented.
  flows: []
  scope: conversations:read
- description: Advertised in scopes_supported; read bookings (not described on the security page).
  flows: []
  scope: bookings:read
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: The signed-in user's email address.
  flows: []
  scope: email
slug: lazybit-ai-scopes
source_filename: lazybit-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://dashboard.lazybit.ai/.well-known/oauth-protected-resource; https://lazybit.ai/developers/security\ndocs: https://lazybit.ai/developers/security\nscopes:\n- name: setup\n  description: 'Set up a site: add it, install tags, verify the domain, switch products on. Always included when a connection is approved (developers/security: \"Setting up your site and seeing your plan are always included\").'\n- name: plan:read\n  description: See the account plan. Always included.\n- name: agent:configure\n  description: Change the AI agent's settings; can be unticked at approval.\n- name: translate:configure\n  description: Change Translate's settings; can be unticked at approval.\n- name: analytics:read\n  description: See usage and what visitors ask about; can be unticked at approval.\n- name: conversations:read\n  description: Advertised in scopes_supported; the security page states a connected assistant cannot read visitors'\
  \ conversations, so its grant is not documented.\n- name: bookings:read\n  description: Advertised in scopes_supported; read bookings (not described on the security page).\n- name: openid\n  description: OpenID Connect sign-in.\n- name: email\n  description: The signed-in user's email address.\nnote: Scope names verbatim from the served protected-resource and authorization-server metadata; descriptions map them to the permissions listed on https://lazybit.ai/developers/security where that page describes them.\n"
source_yaml_url: https://artifacts.apis.io/lazybit-ai/scopes/lazybit-ai-scopes.yml
summary_line: 9 scopes
tags:
- Company
- AI Agents
- Chatbots
- Website Translation
- MCP
- Customer Service
- Localization
- JavaScript SDK
token_bound: false
token_urls: []
---
