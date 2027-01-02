---
authorization_urls: []
description: ''
docs: https://facerating.org/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: FaceRating.org Scopes
name_suffix: OAuth Scopes
note: scopes_supported as published in the provider's protected-resource and authorization-server metadata; these are OpenID Connect identity scopes, no product-level permission scopes are documented.
oauth_evidence: true
overview: 'FaceRating.org publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the FaceRating.org API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FaceRating.org
provider_slug: facerating-org
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims (name)
  flows: []
  scope: profile
- description: Email address claims
  flows: []
  scope: email
- description: Refresh token for renewing access
  flows: []
  scope: offline_access
slug: facerating-org-scopes
source_filename: facerating-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source:

  - https://facerating.org/.well-known/oauth-protected-resource

  - https://facerating.org/.well-known/oauth-authorization-server

  docs: https://facerating.org/mcp-server

  note: scopes_supported as published in the provider''s protected-resource and authorization-server metadata; these are OpenID Connect identity scopes, no product-level permission scopes are documented.

  scopes:

  - {name: openid, description: OpenID Connect sign-in}

  - {name: profile, description: Basic profile claims (name)}

  - {name: email, description: Email address claims}

  - {name: offline_access, description: Refresh token for renewing access}

  '
source_yaml_url: https://artifacts.apis.io/facerating-org/scopes/facerating-org-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Computer Vision
- Face Analysis
- MCP
- Consumer
- Image Generation
token_bound: false
token_urls: []
---
