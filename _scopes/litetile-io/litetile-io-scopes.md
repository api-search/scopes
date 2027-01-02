---
authorization_urls: []
description: ''
docs: https://www.litetile.io/docs/ai/connect-by-signing-in
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: litetile Scopes
name_suffix: OAuth Scopes
note: Scope names are from the served oauth-protected-resource and oauth-authorization-server documents; descriptions are paraphrased from the sign-in docs.
oauth_evidence: true
overview: 'litetile publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the litetile API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: litetile
provider_slug: litetile-io
schemes: []
scope_count: 2
scope_names:
- edit
- code
scopes:
- description: Read the sites you ticked and draft changes to pages, blocks, brand, media and settings (default scope requested by the MCP server WWW-Authenticate challenge).
  flows: []
  scope: edit
- description: Edit custom code and Embed blocks; granted only when "Allow custom code and embeds" is switched on at sign-in (custom code needs Studio).
  flows: []
  scope: code
slug: litetile-io-scopes
source_filename: litetile-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.litetile.io/.well-known/oauth-protected-resource\n- https://app.litetile.io/.well-known/oauth-authorization-server\n- https://www.litetile.io/docs/ai/connect-by-signing-in\ndocs: https://www.litetile.io/docs/ai/connect-by-signing-in\nscopes:\n- name: edit\n  description: Read the sites you ticked and draft changes to pages, blocks, brand, media and settings (default scope requested by the MCP server WWW-Authenticate challenge).\n- name: code\n  description: Edit custom code and Embed blocks; granted only when \"Allow custom code and embeds\" is switched on at sign-in (custom code needs Studio).\nnote: Scope names are from the served oauth-protected-resource and oauth-authorization-server documents; descriptions are paraphrased from the sign-in docs.\n"
source_yaml_url: https://artifacts.apis.io/litetile-io/scopes/litetile-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Website Builder
- MCP
- AI Assistant
- Small Business
- No-Code
- OAuth
token_bound: false
token_urls: []
---
