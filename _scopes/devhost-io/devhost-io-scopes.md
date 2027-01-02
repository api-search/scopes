---
api_specs:
- filename: devhost-io-openapi-generated.yml
  format: yaml
  label: Devhost DNS API
  slug: devhost-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/devhost-io/openapi/_ae-authored/devhost-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://devhost.io/agents/hosting.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Devhost.io Scopes
name_suffix: OAuth Scopes
note: Scope names from scopes_supported in the protected-resource document; the label mapping read/standard/full -> Read only/Websites and DNS/Full access is by order, as the docs name levels not scope strings.
oauth_evidence: true
overview: 'Devhost.io publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Devhost.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Devhost.io
provider_slug: devhost-io
schemes: []
scope_count: 3
scope_names:
- read
- standard
- full
scopes:
- description: Every list/info/check tool. Changes nothing.
  flows: []
  scope: read
- description: Read only, plus site_create, site_check, deploy_create, and all DNS changes. This is what login_start and signups get.
  flows: []
  scope: standard
- description: Plus hosting settings, FTP logins, WordPress installs, apps, and mailbox changes.
  flows: []
  scope: full
slug: devhost-io-scopes
source_filename: devhost-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://devhost.io/.well-known/oauth-protected-resource\n- https://devhost.io/agents/hosting.md\ndocs: https://devhost.io/agents/hosting.md\nscopes:\n- name: read\n  label: Read only\n  description: Every list/info/check tool. Changes nothing.\n- name: standard\n  label: Websites and DNS\n  description: Read only, plus site_create, site_check, deploy_create, and all DNS changes. This is what login_start and signups get.\n- name: full\n  label: Full access\n  description: Plus hosting settings, FTP logins, WordPress installs, apps, and mailbox changes.\nnote: Scope names from scopes_supported in the protected-resource document; the label mapping read/standard/full -> Read only/Websites and DNS/Full access is by order, as the docs name levels not scope strings.\n"
source_yaml_url: https://artifacts.apis.io/devhost-io/scopes/devhost-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Web Hosting
- DNS
- MCP
- Email Hosting
- WordPress
- Static Sites
- AI Agents
token_bound: false
token_urls: []
---
