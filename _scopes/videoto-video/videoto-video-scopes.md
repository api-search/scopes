---
authorization_urls: []
description: ''
docs: https://videoto.video/connect
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: VideoTo.video Scopes
name_suffix: OAuth Scopes
note: Scopes as advertised in the authorization-server and protected-resource metadata. They are OIDC identity scopes; per /connect, consenting gives the app access to start runs, read renders and see the balance, without finer-grained scopes.
oauth_evidence: true
overview: 'VideoTo.video publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the VideoTo.video API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: VideoTo.video
provider_slug: videoto-video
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
- description: Email address and email_verified claims.
  flows: []
  scope: email
- description: Refresh tokens (access refreshes for up to 30 days per /connect).
  flows: []
  scope: offline_access
slug: videoto-video-scopes
source_filename: videoto-video-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://videoto.video/.well-known/oauth-authorization-server\ndocs: https://videoto.video/connect\nnote: Scopes as advertised in the authorization-server and protected-resource metadata. They are OIDC identity scopes; per /connect, consenting gives the app access to start runs, read renders and see the balance, without finer-grained scopes.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile claims (name).\n- name: email\n  description: Email address and email_verified claims.\n- name: offline_access\n  description: Refresh tokens (access refreshes for up to 30 days per /connect).\n"
source_yaml_url: https://artifacts.apis.io/videoto-video/scopes/videoto-video-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Video Generation
- Generative AI
- Artificial Intelligence
- Video Editing
- Image Generation
- MCP
token_bound: false
token_urls: []
---
