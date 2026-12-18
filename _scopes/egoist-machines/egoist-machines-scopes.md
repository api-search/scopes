---
api_specs:
- filename: egoist-machines-academic-api-openapi.yml
  format: yaml
  label: Egoist Machines Academic API
  slug: egoist-machines-academic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-academic-api-openapi.yml
- filename: egoist-machines-agent-api-openapi.yml
  format: yaml
  label: Egoist Machines Agent API
  slug: egoist-machines-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-agent-api-openapi.yml
- filename: egoist-machines-models-api-openapi.yml
  format: yaml
  label: Egoist Machines Models API
  slug: egoist-machines-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-models-api-openapi.yml
- filename: egoist-machines-partner-api-openapi.yml
  format: yaml
  label: Egoist Machines Partner API
  slug: egoist-machines-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-partner-api-openapi.yml
- filename: egoist-machines-rewrites-api-openapi.yml
  format: yaml
  label: Egoist Machines Rewrites API
  slug: egoist-machines-rewrites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-rewrites-api-openapi.yml
- filename: egoist-machines-writes-api-openapi.yml
  format: yaml
  label: Egoist Machines Writes API
  slug: egoist-machines-writes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/egoist-machines/openapi/egoist-machines-writes-api-openapi.yml
authorization_urls: []
description: ''
docs: https://ego.ist/llms.mdx/sign-in
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Egoist Machines Scopes
name_suffix: OAuth Scopes
note: Neither OpenAPI declares oauth2 schemes (derive-oauth-scopes.py found none); scopes are documented in prose. Passport "Four scopes exist, and there is no wildcard."
oauth_evidence: true
overview: 'Egoist Machines publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Egoist Machines API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Egoist Machines
provider_slug: egoist-machines
schemes: []
scope_count: 5
scope_names:
- ink.rewrite
- openid
- profile
- email
- memory
scopes:
- description: Covers Ink account status, available models, writing tools and owned jobs and results. Grants no Passport memory access. The only Ink scope.
  flows: []
  scope: ink.rewrite
- description: Turns the request into a sign-in. Releases `sub`, and makes `/userinfo` available.
  flows: []
  scope: openid
- description: Releases `name` and `picture`, when the account has them set.
  flows: []
  scope: profile
- description: Releases `email` and `email_verified`.
  flows: []
  scope: email
- description: Lets the same access token read memory over MCP.
  flows: []
  scope: memory
slug: egoist-machines-scopes
source_filename: egoist-machines-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://ego.ist/llms.mdx/sign-in\ndocs: https://ego.ist/llms.mdx/sign-in\ndocs_additional:\n- https://ink.ego.ist/docs/mcp.md\nnote: Neither OpenAPI declares oauth2 schemes (derive-oauth-scopes.py found none); scopes are documented in prose. Passport \"Four scopes exist, and there is no wildcard.\"\nscopes:\n- name: ink.rewrite\n  api: Ink MCP\n  description: Covers Ink account status, available models, writing tools and owned jobs and results. Grants no Passport memory access. The only Ink scope.\n  source: https://ink.ego.ist/docs/mcp.md\n- name: openid\n  api: AI Passport sign-in\n  description: Turns the request into a sign-in. Releases `sub`, and makes `/userinfo` available.\n  consent_text: Confirm your identity\n- name: profile\n  api: AI Passport sign-in\n  description: Releases `name` and `picture`, when the account has them set.\n  consent_text: See your name and profile picture\n- name: email\n  api: AI Passport\
  \ sign-in\n  description: Releases `email` and `email_verified`.\n  consent_text: See your email address\n- name: memory\n  api: AI Passport sign-in\n  description: Lets the same access token read memory over MCP.\n  consent_text: Read your AI Passport portable memory\n"
source_yaml_url: https://artifacts.apis.io/egoist-machines/scopes/egoist-machines-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Artificial Intelligence
- AI Writing
- Personal Context
- MCP
- Identity
- Y Combinator
token_bound: false
token_urls: []
---
