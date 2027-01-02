---
api_specs:
- filename: notifar-io-openapi-generated.yml
  format: yaml
  label: Notifario REST API
  slug: notifar-io-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notifar-io/openapi/_ae-authored/notifar-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://notifar.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Notifario Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Notifario publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Notifario API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Notifario
provider_slug: notifar-io
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: 'View-only access ("Только просмотр"): read tools such as monitors, results, uptime, incidents, status pages and run_check.'
  flows: []
  scope: read
- description: 'View and manage ("Просмотр и управление"): adds write tools to create, update, pause, resume, retype and delete monitors, maintenance windows and status pages.'
  flows: []
  scope: write
slug: notifar-io-scopes
source_filename: notifar-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://notifar.io/.well-known/oauth-protected-resource\n- https://notifar.io/docs/mcp\ndocs: https://notifar.io/docs/mcp\nscopes:\n- name: read\n  description: 'View-only access (\"Только просмотр\"): read tools such as monitors, results, uptime, incidents, status pages and run_check.'\n- name: write\n  description: 'View and manage (\"Просмотр и управление\"): adds write tools to create, update, pause, resume, retype and delete monitors, maintenance windows and status pages.'\n"
source_yaml_url: https://artifacts.apis.io/notifar-io/scopes/notifar-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Monitoring
- Uptime Monitoring
- Website Monitoring
- Server Monitoring
- SSL Monitoring
- Incidents
- Status Pages
- MCP
- Russia
token_bound: false
token_urls: []
---
