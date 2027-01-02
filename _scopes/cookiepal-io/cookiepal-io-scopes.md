---
authorization_urls: []
description: ''
docs: https://cookiepal.io/help-guide/installation/cookiepal-connector-for-claude
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: CookiePal Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CookiePal publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CookiePal API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CookiePal
provider_slug: cookiepal-io
schemes: []
scope_count: 4
scope_names:
- https://mcp.cookiepal.io/tools
- openid
- email
- profile
scopes:
- description: Access to the CookiePal MCP tools (the only scope the protected resource advertises).
  flows: []
  scope: https://mcp.cookiepal.io/tools
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Account email address
  flows: []
  scope: email
- description: Basic profile
  flows: []
  scope: profile
slug: cookiepal-io-scopes
source_filename: cookiepal-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.cookiepal.io/.well-known/oauth-authorization-server\ndocs: https://cookiepal.io/help-guide/installation/cookiepal-connector-for-claude\nscopes:\n- name: https://mcp.cookiepal.io/tools\n  description: Access to the CookiePal MCP tools (the only scope the protected resource advertises).\n- name: openid\n  description: OpenID Connect sign-in\n- name: email\n  description: Account email address\n- name: profile\n  description: Basic profile\n"
source_yaml_url: https://artifacts.apis.io/cookiepal-io/scopes/cookiepal-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Consent Management
- Cookies
- Privacy
- GDPR
- MCP
- Compliance
- Google Consent Mode
token_bound: false
token_urls: []
---
