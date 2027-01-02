---
authorization_urls: []
description: ''
docs: https://photorestoration.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: PhotoRestoration.io Scopes
name_suffix: OAuth Scopes
note: Scopes are those advertised by the protected-resource and authorization-server metadata; the docs describe no finer-grained permission model (a token grants a single client access to the MCP resource).
oauth_evidence: true
overview: 'PhotoRestoration.io publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PhotoRestoration.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PhotoRestoration.io
provider_slug: photorestoration-io
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Basic profile claims (name).
  flows: []
  scope: profile
- description: Email address claims (email, email_verified).
  flows: []
  scope: email
- description: Refresh tokens; the docs say the client token "renews itself".
  flows: []
  scope: offline_access
slug: photorestoration-io-scopes
source_filename: photorestoration-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://photorestoration.io/.well-known/oauth-protected-resource\ndocs: https://photorestoration.io/mcp-server\nnote: Scopes are those advertised by the protected-resource and authorization-server metadata; the docs describe no finer-grained permission model (a token grants a single client access to the MCP resource).\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile claims (name).\n- name: email\n  description: Email address claims (email, email_verified).\n- name: offline_access\n  description: Refresh tokens; the docs say the client token \"renews itself\".\n"
source_yaml_url: https://artifacts.apis.io/photorestoration-io/scopes/photorestoration-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Photo Restoration
- Image Processing
- Artificial Intelligence
- MCP
- Colorization
- Consumer
token_bound: false
token_urls: []
---
