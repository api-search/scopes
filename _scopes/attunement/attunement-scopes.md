---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Attunement Scopes
name_suffix: OAuth Scopes
note: Scopes as advertised in scopes_supported of both the protected-resource and authorization-server metadata. No scopes reference page is published; these are standard OIDC scopes, not product-specific permissions.
oauth_evidence: true
overview: 'Attunement publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Attunement API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Attunement
provider_slug: attunement
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (standard OIDC scope).
  flows: []
  scope: openid
- description: Basic profile claims (standard OIDC scope).
  flows: []
  scope: profile
- description: Email claim (standard OIDC scope).
  flows: []
  scope: email
- description: Issue a refresh token (standard OIDC scope; refresh_token grant is advertised).
  flows: []
  scope: offline_access
slug: attunement-scopes
source_filename: attunement-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://app.attunementclinical.com/.well-known/oauth-protected-resource\nnote: Scopes as advertised in scopes_supported of both the protected-resource and authorization-server metadata. No scopes reference page is published; these are standard OIDC scopes, not product-specific permissions.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (standard OIDC scope).\n- name: profile\n  description: Basic profile claims (standard OIDC scope).\n- name: email\n  description: Email claim (standard OIDC scope).\n- name: offline_access\n  description: Issue a refresh token (standard OIDC scope; refresh_token grant is advertised).\n"
source_yaml_url: https://artifacts.apis.io/attunement/scopes/attunement-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Healthcare
- Medical Records
- Behavioral Health
- Clinical Documentation
- Artificial Intelligence
- Medical-Legal
token_bound: false
token_urls: []
---
