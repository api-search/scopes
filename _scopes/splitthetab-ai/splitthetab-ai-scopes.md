---
authorization_urls: []
description: ''
docs: https://splitthetab.ai/assistants
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Split the Tab Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Split the Tab publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Split the Tab API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Split the Tab
provider_slug: splitthetab-ai
schemes: []
scope_count: 2
scope_names:
- bills
- offline_access
scopes:
- description: Access to the user's Split the Tab bills through the MCP connector (the only scope the protected resource advertises). The provider publishes no further description.
  flows: []
  scope: bills
- description: Standard refresh-token scope advertised by the authorization server.
  flows: []
  scope: offline_access
slug: splitthetab-ai-scopes
source_filename: splitthetab-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://splitthetab.ai/.well-known/oauth-authorization-server\n- https://splitthetab.ai/.well-known/oauth-protected-resource\ndocs: https://splitthetab.ai/assistants\nscopes:\n- name: bills\n  description: Access to the user's Split the Tab bills through the MCP connector (the only scope the protected resource advertises). The provider publishes no further description.\n  source: https://splitthetab.ai/.well-known/oauth-protected-resource\n- name: offline_access\n  description: Standard refresh-token scope advertised by the authorization server.\n  source: https://splitthetab.ai/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/splitthetab-ai/scopes/splitthetab-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Bill Splitting
- Payments
- Receipts
- Consumer
- MCP
- AI Assistant
- Restaurant
token_bound: false
token_urls: []
---
