---
authorization_urls: []
description: ''
docs: https://developer.wealth.com/advisor/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Wealth.com Scopes
name_suffix: OAuth Scopes
note: 'Docs: "standard OIDC scopes (for example, openid, email, profile) and any configured custom scopes can be requested during authorization. Admission to endpoints is based on a valid access token; fine-grained authorization is applied server-side using the signed-in advisor''s profile and team membership." No custom scope list is published.'
oauth_evidence: true
overview: 'Wealth.com publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wealth.com API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wealth.com
provider_slug: wealth
schemes: []
scope_count: 3
scope_names:
- openid
- email
- profile
scopes:
- description: Standard OIDC scope, listed as an example of requestable scopes.
  flows: []
  scope: openid
- description: Standard OIDC scope, listed as an example of requestable scopes.
  flows: []
  scope: email
- description: Standard OIDC scope, listed as an example of requestable scopes.
  flows: []
  scope: profile
slug: wealth-scopes
source_filename: wealth-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Wealth.com OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://developer.wealth.com/advisor/authentication\ndocs: https://developer.wealth.com/advisor/authentication\nscopes:\n- name: openid\n  description: Standard OIDC scope, listed as an example of requestable scopes.\n- name: email\n  description: Standard OIDC scope, listed as an example of requestable scopes.\n- name: profile\n  description: Standard OIDC scope, listed as an example of requestable scopes.\nnote: 'Docs: \"standard OIDC scopes (for example, openid, email, profile) and any configured custom scopes can be requested during authorization. Admission to endpoints is based on a valid access token; fine-grained authorization is applied server-side using the signed-in advisor''s profile and team membership.\" No custom scope list is published.'\n"
source_yaml_url: https://artifacts.apis.io/wealth/scopes/wealth-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Estate Planning
- Tax Planning
- Wealth Management
- Financial Advisors
- Fintech
- Artificial Intelligence
token_bound: false
token_urls: []
---
