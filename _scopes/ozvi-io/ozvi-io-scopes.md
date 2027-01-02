---
api_specs:
- filename: ozvi-io-account-api-openapi.yml
  format: yaml
  label: Ozvi Account API
  slug: ozvi-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-account-api-openapi.yml
- filename: ozvi-io-board-api-openapi.yml
  format: yaml
  label: Ozvi Board API
  slug: ozvi-io-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-board-api-openapi.yml
- filename: ozvi-io-changelog-api-openapi.yml
  format: yaml
  label: Ozvi Changelog API
  slug: ozvi-io-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-changelog-api-openapi.yml
- filename: ozvi-io-comments-api-openapi.yml
  format: yaml
  label: Ozvi Comments API
  slug: ozvi-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-comments-api-openapi.yml
- filename: ozvi-io-integrations-api-openapi.yml
  format: yaml
  label: Ozvi Integrations API
  slug: ozvi-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-integrations-api-openapi.yml
- filename: ozvi-io-items-api-openapi.yml
  format: yaml
  label: Ozvi Items API
  slug: ozvi-io-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-items-api-openapi.yml
- filename: ozvi-io-people-api-openapi.yml
  format: yaml
  label: Ozvi People API
  slug: ozvi-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-people-api-openapi.yml
- filename: ozvi-io-votes-api-openapi.yml
  format: yaml
  label: Ozvi Votes API
  slug: ozvi-io-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-votes-api-openapi.yml
authorization_urls: []
description: ''
docs: https://ozvi.io/docs/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Ozvi Scopes
name_suffix: OAuth Scopes
note: The same three scopes apply to personal access tokens (REST API and MCP) and to OAuth tokens (MCP only). The effective scope is capped by the token owner's current role.
oauth_evidence: true
overview: 'Ozvi publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ozvi API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ozvi
provider_slug: ozvi-io
schemes: []
scope_count: 3
scope_names:
- read
- write
- triage
scopes:
- description: Read ideas, your own bugs (everything for the team), comments, tags, statuses, the published changelog.
  flows: []
  scope: read
- description: Also file ideas and bugs and comment, as the token's owner.
  flows: []
  scope: write
- description: 'Also status, sub-status, tags, merges, internal notes, voters and votes on behalf of customers, people with their traits, changelog drafts and publishing, exports. Webhooks list: admins only.'
  flows: []
  scope: triage
slug: ozvi-io-scopes
source_filename: ozvi-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://ozvi.io/docs/api\n- https://ozvi.io/docs/mcp\n- https://ozvi.io/.well-known/oauth-protected-resource/feedback/mcp\ndocs: https://ozvi.io/docs/api\nnote: The same three scopes apply to personal access tokens (REST API and MCP) and to OAuth tokens (MCP only). The\n  effective scope is capped by the token owner's current role.\nscopes:\n- name: read\n  description: Read ideas, your own bugs (everything for the team), comments, tags, statuses, the published changelog.\n  who: anyone\n- name: write\n  description: Also file ideas and bugs and comment, as the token's owner.\n  who: anyone\n- name: triage\n  description: 'Also status, sub-status, tags, merges, internal notes, voters and votes on behalf of customers,\n    people with their traits, changelog drafts and publishing, exports. Webhooks list: admins only.'\n  who: team members\n"
source_yaml_url: https://artifacts.apis.io/ozvi-io/scopes/ozvi-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Customer Feedback
- Bug Reporting
- Feature Requests
- Product Roadmap
- Changelog
- MCP
- Webhook
- Self-Hosted
token_bound: false
token_urls: []
---
