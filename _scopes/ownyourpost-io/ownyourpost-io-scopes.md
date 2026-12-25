---
authorization_urls: []
description: ''
docs: https://github.com/mack-levine/ownyourpost-app/blob/HEAD/docs/api.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Own Your Post Scopes
name_suffix: OAuth Scopes
note: Scopes are not OAuth scope strings in a spec; they are the two access levels a key or an OAuth consent grants, chosen per business on /oauth/consent and saved as API key rows.
oauth_evidence: true
overview: 'Own Your Post publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Own Your Post API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Own Your Post
provider_slug: ownyourpost-io
schemes: []
scope_count: 2
scope_names:
- read
- read-write
scopes:
- description: Read the business's accounts and posts (GET /accounts, GET /posts, GET /posts/{id}; list_accounts, list_posts, get_post).
  flows: []
  scope: read
- description: '"read, save posts that wait for approval, and cancel posts that have not gone out" (adds POST /posts, POST /posts/{id}/cancel, POST /media and the MCP write tools). Never approve, delete, disconnect or change billing.'
  flows: []
  scope: read-write
slug: ownyourpost-io-scopes
source_filename: ownyourpost-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://github.com/mack-levine/ownyourpost-app/blob/HEAD/docs/api.md\ndocs: https://github.com/mack-levine/ownyourpost-app/blob/HEAD/docs/api.md\nnote: Scopes are not OAuth scope strings in a spec; they are the two access levels a key or an OAuth consent grants, chosen per business on /oauth/consent and saved as API key rows.\nscopes:\n- name: read\n  description: Read the business's accounts and posts (GET /accounts, GET /posts, GET /posts/{id}; list_accounts, list_posts, get_post).\n- name: read-write\n  description: '\"read, save posts that wait for approval, and cancel posts that have not gone out\" (adds POST /posts, POST /posts/{id}/cancel, POST /media and the MCP write tools). Never approve, delete, disconnect or change billing.'\n"
source_yaml_url: https://artifacts.apis.io/ownyourpost-io/scopes/ownyourpost-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Social Media
- Scheduling
- Content Publishing
- Open Source
- MCP
- AI Agents
- Marketing
token_bound: false
token_urls: []
---
