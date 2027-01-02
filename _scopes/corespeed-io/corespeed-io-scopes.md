---
api_specs:
- filename: corespeed-io-openapi-generated.yml
  format: yaml
  label: CoreSpeed API
  slug: corespeed-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corespeed-io/openapi/_ae-authored/corespeed-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://corespeed.io/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: CoreSpeed Scopes
name_suffix: OAuth Scopes
note: API keys carry their own scope (a list of accounts and tools, set with manage__keys_create) and permission slugs such as integrations:manage, members:manage and billing:manage; those are documented on https://corespeed.io/docs/reference/tools/manage, not OAuth scopes.
oauth_evidence: true
overview: 'CoreSpeed publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CoreSpeed API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CoreSpeed
provider_slug: corespeed-io
schemes: []
scope_count: 4
scope_names:
- email
- offline_access
- openid
- profile
scopes:
- description: Listed in scopes_supported of the authorization server metadata (standard OpenID Connect scope).
  flows: []
  scope: email
- description: Listed in scopes_supported of the authorization server metadata (standard OpenID Connect scope).
  flows: []
  scope: offline_access
- description: Listed in scopes_supported of the authorization server metadata (standard OpenID Connect scope).
  flows: []
  scope: openid
- description: Listed in scopes_supported of the authorization server metadata (standard OpenID Connect scope).
  flows: []
  scope: profile
slug: corespeed-io-scopes
source_filename: corespeed-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: CoreSpeed OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://login.corespeed.io/.well-known/oauth-authorization-server\ndocs: https://corespeed.io/docs/authentication\nscopes:\n- name: email\n  description: Listed in scopes_supported of the authorization server metadata (standard OpenID Connect scope).\n- name: offline_access\n  description: Listed in scopes_supported of the authorization server metadata (standard OpenID Connect scope).\n- name: openid\n  description: Listed in scopes_supported of the authorization server metadata (standard OpenID Connect scope).\n- name: profile\n  description: Listed in scopes_supported of the authorization server metadata (standard OpenID Connect scope).\nnote: API keys carry their own scope (a list of accounts and tools, set with manage__keys_create) and permission slugs such as integrations:manage, members:manage and billing:manage; those are documented on https://corespeed.io/docs/reference/tools/manage, not\
  \ OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/corespeed-io/scopes/corespeed-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- MCP
- AI Agents
- Agent Memory
- Connectors
- OAuth
- Media Generation
- Web Scraping
- CLI
token_bound: false
token_urls: []
---
