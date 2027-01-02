---
authorization_urls: []
description: ''
docs: https://amorphous.one/docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Amorphous Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Amorphous publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Amorphous API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Amorphous
provider_slug: amorphous-one
schemes: []
scope_count: 3
scope_names:
- amorphous
- openid
- email
scopes:
- description: Access to Amorphous as the signed-in person (required by the MCP server per WWW-Authenticate and protected-resource metadata)
  flows: []
  scope: amorphous
- description: OpenID Connect sign-in (advertised by the authorization server)
  flows: []
  scope: openid
- description: Email address (advertised by the authorization server)
  flows: []
  scope: email
slug: amorphous-one-scopes
source_filename: amorphous-one-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://amorphous.one/.well-known/oauth-authorization-server\n- https://amorphous.one/.well-known/oauth-protected-resource/mcp\ndocs: https://amorphous.one/docs\nscopes:\n- name: amorphous\n  description: Access to Amorphous as the signed-in person (required by the MCP server per WWW-Authenticate and protected-resource metadata)\n- name: openid\n  description: OpenID Connect sign-in (advertised by the authorization server)\n- name: email\n  description: Email address (advertised by the authorization server)\n"
source_yaml_url: https://artifacts.apis.io/amorphous-one/scopes/amorphous-one-scopes.yml
summary_line: 3 scopes
tags:
- Company
- AI Agents
- MCP
- App Hosting
- No-Code
- Collaboration
- Developer Tools
- OAuth
token_bound: false
token_urls: []
---
