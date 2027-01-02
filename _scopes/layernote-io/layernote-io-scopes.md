---
authorization_urls: []
description: ''
docs: https://layernote.io/docs/ai-access
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: layernote Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'layernote publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the layernote API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: layernote
provider_slug: layernote-io
schemes: []
scope_count: 2
scope_names:
- feedback
- offline_access
scopes:
- description: Access to the feedback in the projects the signed-in person reaches in the chosen workspace (the only scope the MCP protected resource advertises).
  flows: []
  scope: feedback
- description: Refresh tokens (authorization server scopes_supported).
  flows: []
  scope: offline_access
slug: layernote-io-scopes
source_filename: layernote-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://app.layernote.io/.well-known/oauth-authorization-server\n- https://app.layernote.io/.well-known/oauth-protected-resource\ndocs: https://layernote.io/docs/ai-access\nscopes:\n- name: feedback\n  description: Access to the feedback in the projects the signed-in person reaches in the chosen workspace (the\n    only scope the MCP protected resource advertises).\n- name: offline_access\n  description: Refresh tokens (authorization server scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/layernote-io/scopes/layernote-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Annotation
- Design Feedback
- Website Feedback
- Collaboration
- MCP
- Webhook
- Agencies
token_bound: false
token_urls: []
---
