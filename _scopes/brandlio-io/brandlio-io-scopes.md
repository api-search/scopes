---
authorization_urls: []
description: ''
docs: https://github.com/brandlio-io/brandlio-mcp/blob/main/docs/authentication.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Brandlio Scopes
name_suffix: OAuth Scopes
note: Access is not partitioned by OAuth scope; least privilege is achieved by connecting only needed platforms and by brand-scoped PATs.
oauth_evidence: true
overview: 'Brandlio publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Brandlio API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Brandlio
provider_slug: brandlio-io
schemes: []
scope_count: 2
scope_names:
- openid
- email
scopes:
- description: OpenID Connect sign-in (scopes_supported on the authorization server; requested in the 401 WWW-Authenticate challenge).
  flows: []
  scope: openid
- description: Access to the signed-in user email (scopes_supported; requested in the 401 WWW-Authenticate challenge).
  flows: []
  scope: email
slug: brandlio-io-scopes
source_filename: brandlio-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.brandlio.io/.well-known/oauth-authorization-server (scopes_supported); https://mcp.brandlio.io/.well-known/oauth-protected-resource/api/mcp\ndocs: https://github.com/brandlio-io/brandlio-mcp/blob/main/docs/authentication.md\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported on the authorization server; requested in the 401 WWW-Authenticate challenge).\n- name: email\n  description: Access to the signed-in user email (scopes_supported; requested in the 401 WWW-Authenticate challenge).\nnote: Access is not partitioned by OAuth scope; least privilege is achieved by connecting only needed platforms and by brand-scoped PATs.\n"
source_yaml_url: https://artifacts.apis.io/brandlio-io/scopes/brandlio-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- MCP
- Marketing
- Advertising
- E-Commerce
- Analytics
- AI Agents
- PPC
token_bound: false
token_urls: []
---
