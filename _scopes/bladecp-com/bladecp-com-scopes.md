---
api_specs:
- filename: bladecp-com-openapi.yml
  format: yaml
  label: BladeCP Customer API
  slug: bladecp-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bladecp-com/openapi/bladecp-com-openapi.yml
authorization_urls: []
description: ''
docs: https://developers.bladecp.com/getting-started/api-keys.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: BladeCP Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to bcp_* API keys (personal keys listed; partner keys add provisioning, usage and vibe scopes).
oauth_evidence: true
overview: 'BladeCP publishes 14 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BladeCP API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BladeCP
provider_slug: bladecp-com
schemes: []
scope_count: 14
scope_names:
- customer:read
- provisions:read
- domains:write
- wordpress:write
- apps:read
- apps:install
- components:read
- migrations:read
- migrations:write
- gpu:read
- ai:read
- wallet:read
- gpu:write
- ai:write
scopes:
- description: Read your account (GET /customer/me).
  flows: []
  scope: customer:read
- description: Read your servers and their domains.
  flows: []
  scope: provisions:read
- description: Add and remove domains on your servers.
  flows: []
  scope: domains:write
- description: Update WordPress, its plugins and themes on your servers.
  flows: []
  scope: wordpress:write
- description: Read the app catalog.
  flows: []
  scope: apps:read
- description: Install apps on your servers.
  flows: []
  scope: apps:install
- description: Read the component catalog.
  flows: []
  scope: components:read
- description: List and follow your migrations and the destinations available to them.
  flows: []
  scope: migrations:read
- description: Create migrations, upload backups, review, approve, cancel and retry them.
  flows: []
  scope: migrations:write
- description: See your GPU machines, their usage and the GPU catalog.
  flows: []
  scope: gpu:read
- description: See AI models, your model keys (never the secret) and their usage.
  flows: []
  scope: ai:read
- description: See your balance and its statement.
  flows: []
  scope: wallet:read
- description: Create, hibernate, restart and delete GPU machines, and add and remove their SSH keys. Spends money.
  flows: []
  scope: gpu:write
- description: Create, change and revoke model keys and set their limits. Spends money.
  flows: []
  scope: ai:write
slug: bladecp-com-scopes
source_filename: bladecp-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: BladeCP API key scopes\ngenerated: '2026-12-17'\nmethod: searched\nsource: https://developers.bladecp.com/getting-started/api-keys.md\ndocs: https://developers.bladecp.com/getting-started/api-keys.md\nnote: Scopes are attached to bcp_* API keys (personal keys listed; partner keys add provisioning, usage and vibe scopes).\nscopes:\n- name: customer:read\n  description: Read your account (GET /customer/me).\n- name: provisions:read\n  description: Read your servers and their domains.\n- name: domains:write\n  description: Add and remove domains on your servers.\n- name: wordpress:write\n  description: Update WordPress, its plugins and themes on your servers.\n- name: apps:read\n  description: Read the app catalog.\n- name: apps:install\n  description: Install apps on your servers.\n- name: components:read\n  description: Read the component catalog.\n- name: migrations:read\n  description: List and follow your migrations and the destinations available to them.\n- name: migrations:write\n\
  \  description: Create migrations, upload backups, review, approve, cancel and retry them.\n- name: gpu:read\n  description: See your GPU machines, their usage and the GPU catalog.\n- name: ai:read\n  description: See AI models, your model keys (never the secret) and their usage.\n- name: wallet:read\n  description: See your balance and its statement.\n- name: gpu:write\n  description: Create, hibernate, restart and delete GPU machines, and add and remove their SSH keys. Spends money.\n- name: ai:write\n  description: Create, change and revoke model keys and set their limits. Spends money.\n"
source_yaml_url: https://artifacts.apis.io/bladecp-com/scopes/bladecp-com-scopes.yml
summary_line: 14 scopes
tags:
- Company
- Web Hosting
- cPanel
- GPU
- AI Models
- OpenAI-Compatible
- WordPress
- Migrations
- WHMCS
- MCP
token_bound: false
token_urls: []
---
