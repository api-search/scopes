---
authorization_urls: []
description: ''
docs: https://bumblebeez.ai/docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: BrowserBox Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'BrowserBox publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BrowserBox API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BrowserBox
provider_slug: browserbox-io
schemes: []
scope_count: 3
scope_names:
- browser:use
- openid
- offline_access
scopes:
- description: Scope advertised in scopes_supported by the protected-resource metadata of the Bumblebeez MCP server; covers use of the hosted browser tools.
  flows: []
  scope: browser:use
- description: OpenID Connect scope listed in scopes_supported by the authorization server metadata.
  flows: []
  scope: openid
- description: Refresh-token scope listed in scopes_supported by the authorization server metadata (grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: browserbox-io-scopes
source_filename: browserbox-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: BrowserBox OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://agents.browserbox.io/.well-known/oauth-protected-resource/oauth/mcp\ndocs: https://bumblebeez.ai/docs\nscopes:\n- name: browser:use\n  description: Scope advertised in scopes_supported by the protected-resource metadata of the Bumblebeez MCP server; covers use of the hosted browser tools.\n  resource: https://agents.browserbox.io/oauth/mcp\n- name: openid\n  description: OpenID Connect scope listed in scopes_supported by the authorization server metadata.\n  source: https://auth.agents.browserbox.io/.well-known/oauth-authorization-server\n- name: offline_access\n  description: Refresh-token scope listed in scopes_supported by the authorization server metadata (grant_types_supported includes refresh_token).\n  source: https://auth.agents.browserbox.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/browserbox-io/scopes/browserbox-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Remote Browser Isolation
- Browser
- Security
- MCP
- AI Agents
- Self-Hosted
- Web Components
token_bound: false
token_urls: []
---
