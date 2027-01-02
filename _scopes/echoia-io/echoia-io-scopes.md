---
api_specs:
- filename: echoia-io-openapi-generated.yml
  format: yaml
  label: Echoia Public API
  slug: echoia-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echoia-io/openapi/_ae-authored/echoia-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://www.echoia.io/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Echoia Scopes
name_suffix: OAuth Scopes
note: Scopes are granted at creation and cannot be widened afterwards. A request outside the token scopes returns 403 naming the missing scope.
oauth_evidence: true
overview: 'Echoia publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Echoia API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Echoia
provider_slug: echoia-io
schemes: []
scope_count: 4
scope_names:
- read
- write
- publish
- engage
scopes:
- description: Accounts, posts, post stats, comments
  flows: []
  scope: read
- description: Create drafts and scheduled posts
  flows: []
  scope: write
- description: Publish a post the moment it is created
  flows: []
  scope: publish
- description: Reply to comments as your accounts
  flows: []
  scope: engage
slug: echoia-io-scopes
source_filename: echoia-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Echoia OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://www.echoia.io/docs/authentication\ndocs: https://www.echoia.io/docs/authentication\nscopes:\n- name: read\n  description: Accounts, posts, post stats, comments\n  acts_publicly: false\n- name: write\n  description: Create drafts and scheduled posts\n  acts_publicly: false\n- name: publish\n  description: Publish a post the moment it is created\n  acts_publicly: true\n- name: engage\n  description: Reply to comments as your accounts\n  acts_publicly: true\noauth:\n  authorization_server: https://app.echoia.io\n  metadata: https://app.echoia.io/.well-known/oauth-authorization-server\nnote: Scopes are granted at creation and cannot be widened afterwards. A request outside the token scopes returns 403 naming the missing scope.\n"
source_yaml_url: https://artifacts.apis.io/echoia-io/scopes/echoia-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Social Media
- Social Media Management
- Scheduling
- Publishing
- Comments
- Analytics
- MCP
- Agents
token_bound: false
token_urls: []
---
