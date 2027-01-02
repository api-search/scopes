---
authorization_urls: []
description: ''
docs: https://cometweb.io/insight/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: CometWeb Scopes
name_suffix: OAuth Scopes
note: 'Docs describe read access by default with write in separate scopes: tasks, scans after you approve the quote, IndexNow submission.'
oauth_evidence: true
overview: 'CometWeb publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CometWeb API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CometWeb
provider_slug: cometweb-io
schemes: []
scope_count: 7
scope_names:
- projects.read
- tasks.write
- indexnow.write
- scans.write
- analytics.read
- pen.read
- pen.write
scopes:
- description: ''
  flows: []
  scope: projects.read
- description: ''
  flows: []
  scope: tasks.write
- description: ''
  flows: []
  scope: indexnow.write
- description: ''
  flows: []
  scope: scans.write
- description: ''
  flows: []
  scope: analytics.read
- description: ''
  flows: []
  scope: pen.read
- description: ''
  flows: []
  scope: pen.write
slug: cometweb-io-scopes
source_filename: cometweb-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.cometweb.io/.well-known/oauth-protected-resource\n- https://app.cometweb.io/.well-known/oauth-authorization-server\ndocs: https://cometweb.io/insight/mcp\nresource: https://app.cometweb.io/api/mcp\nscopes:\n- name: projects.read\n  source: scopes_supported\n- name: tasks.write\n  source: scopes_supported\n- name: indexnow.write\n  source: scopes_supported\n- name: scans.write\n  source: scopes_supported\n- name: analytics.read\n  source: scopes_supported\n- name: pen.read\n  source: scopes_supported\n- name: pen.write\n  source: scopes_supported\nnote: 'Docs describe read access by default with write in separate scopes: tasks, scans after you approve the quote, IndexNow submission.'\n"
source_yaml_url: https://artifacts.apis.io/cometweb-io/scopes/cometweb-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Website Audit
- SEO
- Accessibility
- Performance
- MCP
- AI Agents
- Open Source
token_bound: false
token_urls: []
---
