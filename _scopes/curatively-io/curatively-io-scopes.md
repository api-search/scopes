---
authorization_urls: []
description: ''
docs: https://curatively.io/connect
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Curatively Scopes
name_suffix: OAuth Scopes
note: Vault access level (Read only vs Read and save) is chosen at connect time and managed in Account -> AI tools; it is not published as OAuth scope strings.
oauth_evidence: true
overview: 'Curatively publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Curatively API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Curatively
provider_slug: curatively-io
schemes: []
scope_count: 2
scope_names:
- openid
- email
scopes:
- description: OpenID Connect sign-in (scopes_supported in the protected resource metadata).
  flows: []
  scope: openid
- description: The email address of the Curatively account (scopes_supported in the protected resource metadata).
  flows: []
  scope: email
slug: curatively-io-scopes
source_filename: curatively-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://curatively.io/.well-known/oauth-protected-resource\ndocs: https://curatively.io/connect\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported in the protected resource metadata).\n- name: email\n  description: The email address of the Curatively account (scopes_supported in the protected resource metadata).\nnote: Vault access level (Read only vs Read and save) is chosen at connect time and managed in Account -> AI tools; it is not published as OAuth scope strings.\n"
source_yaml_url: https://artifacts.apis.io/curatively-io/scopes/curatively-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Design Inspiration
- Moodboards
- Visual Bookmarks
- MCP
- Artificial Intelligence
- Productivity
token_bound: false
token_urls: []
---
