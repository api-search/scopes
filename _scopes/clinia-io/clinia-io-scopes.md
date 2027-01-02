---
api_specs:
- filename: clinia-io-public-api-openapi.yml
  format: yaml
  label: Clinia Public API
  slug: clinia-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clinia-io/openapi/clinia-io-public-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.clinia.io/guias/aplicativos-de-ia/aplicativos-de-ia.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Clinia Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Clinia publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Clinia API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Clinia
provider_slug: clinia-io
schemes: []
scope_count: 2
scope_names:
- clinia:read
- clinia:write
scopes:
- description: 'Read what the connected user''s role can see: conversations, contacts and CRM, statistics, AI agents, automation flows, knowledge base (patient identifiers masked).'
  flows: []
  scope: clinia:read
- description: Create and change records the role allows (conversations, CRM, AI agents and guidelines, flows, quick replies, tags, forms, settings). Requires opting into the change permission on the Clinia consent screen and a per-change confirmation; never deletes data.
  flows: []
  scope: clinia:write
slug: clinia-io-scopes
source_filename: clinia-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://clinia-ai.clinia.io/.well-known/oauth-protected-resource/mcp\n- https://docs.clinia.io/guias/aplicativos-de-ia/aplicativos-de-ia.md\ndocs: https://docs.clinia.io/guias/aplicativos-de-ia/aplicativos-de-ia.md\nscopes:\n- name: clinia:read\n  description: 'Read what the connected user''s role can see: conversations, contacts and CRM, statistics, AI agents, automation flows, knowledge base (patient identifiers masked).'\n- name: clinia:write\n  description: Create and change records the role allows (conversations, CRM, AI agents and guidelines, flows, quick replies, tags, forms, settings). Requires opting into the change permission on the Clinia consent screen and a per-change confirmation; never deletes data.\n"
source_yaml_url: https://artifacts.apis.io/clinia-io/scopes/clinia-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Healthcare
- WhatsApp
- Artificial Intelligence
- MCP
- Clinics
- CRM
- Brazil
token_bound: false
token_urls: []
---
