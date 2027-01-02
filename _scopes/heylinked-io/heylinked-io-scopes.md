---
api_specs:
- filename: heylinked-io-campaigns-api-openapi.yml
  format: yaml
  label: HeyLinked Campaigns API
  slug: heylinked-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-campaigns-api-openapi.yml
- filename: heylinked-io-companies-api-openapi.yml
  format: yaml
  label: HeyLinked Companies API
  slug: heylinked-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-companies-api-openapi.yml
- filename: heylinked-io-crm-api-openapi.yml
  format: yaml
  label: HeyLinked CRM API
  slug: heylinked-io-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-crm-api-openapi.yml
- filename: heylinked-io-inquiries-api-openapi.yml
  format: yaml
  label: HeyLinked Inquiries API
  slug: heylinked-io-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-inquiries-api-openapi.yml
- filename: heylinked-io-lists-api-openapi.yml
  format: yaml
  label: HeyLinked Lists API
  slug: heylinked-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-lists-api-openapi.yml
- filename: heylinked-io-me-api-openapi.yml
  format: yaml
  label: HeyLinked Me API
  slug: heylinked-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-me-api-openapi.yml
- filename: heylinked-io-options-api-openapi.yml
  format: yaml
  label: HeyLinked Options API
  slug: heylinked-io-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-options-api-openapi.yml
- filename: heylinked-io-people-api-openapi.yml
  format: yaml
  label: HeyLinked People API
  slug: heylinked-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-people-api-openapi.yml
- filename: heylinked-io-replies-api-openapi.yml
  format: yaml
  label: HeyLinked Replies API
  slug: heylinked-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-replies-api-openapi.yml
- filename: heylinked-io-saved-searches-api-openapi.yml
  format: yaml
  label: HeyLinked Saved Searches API
  slug: heylinked-io-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-saved-searches-api-openapi.yml
- filename: heylinked-io-signals-api-openapi.yml
  format: yaml
  label: HeyLinked Signals API
  slug: heylinked-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-signals-api-openapi.yml
- filename: heylinked-io-unlocks-api-openapi.yml
  format: yaml
  label: HeyLinked Unlocks API
  slug: heylinked-io-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-unlocks-api-openapi.yml
- filename: heylinked-io-webhooks-api-openapi.yml
  format: yaml
  label: HeyLinked Webhooks API
  slug: heylinked-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heylinked-io/openapi/heylinked-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://heylinked.io/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: HeyLinked Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'HeyLinked publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the HeyLinked API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HeyLinked
provider_slug: heylinked-io
schemes: []
scope_count: 9
scope_names:
- read
- unlock
- campaigns
- signals
- leads
- team
- compliance
- phone
- mail
scopes:
- description: Search, profiles, lists, saved searches, campaigns, replies, signals, tasks, company profile.
  flows: []
  scope: read
- description: Opens a company or a person. Found contact data costs credits.
  flows: []
  scope: unlock
- description: 'Everything that changes data, sends messages, spends credits or deletes: lists, prospects, tasks, campaigns, automations, email, phone, team and settings. Sending, credits and deleting additionally need confirm: true.'
  flows: []
  scope: campaigns
- description: Posts an inbound event, for example from a shop or the CRM.
  flows: []
  scope: signals
- description: Creates a lead as an inquiry and records the consent with its wording. With an Idempotency-Key there are no duplicates. Does not start a campaign.
  flows: []
  scope: leads
- description: ''
  flows: []
  scope: team
- description: ''
  flows: []
  scope: compliance
- description: ''
  flows: []
  scope: phone
- description: ''
  flows: []
  scope: mail
slug: heylinked-io-scopes
source_filename: heylinked-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://heylinked.io/developers\ndocs: https://heylinked.io/developers\nname: HeyLinked OAuth scopes\nauthorization_server: https://heylinked.io\nscopes:\n- name: read\n  description: Search, profiles, lists, saved searches, campaigns, replies, signals, tasks, company profile.\n  source: https://heylinked.io/developers\n- name: unlock\n  description: Opens a company or a person. Found contact data costs credits.\n  source: https://heylinked.io/developers\n- name: campaigns\n  description: 'Everything that changes data, sends messages, spends credits or deletes: lists, prospects, tasks, campaigns, automations, email, phone, team and settings. Sending, credits and deleting additionally\n    need confirm: true.'\n  source: https://heylinked.io/developers\n- name: signals\n  description: Posts an inbound event, for example from a shop or the CRM.\n  source: https://heylinked.io/developers\n- name: leads\n  description: Creates\
  \ a lead as an inquiry and records the consent with its wording. With an Idempotency-Key there are no duplicates. Does not start a campaign.\n  source: https://heylinked.io/developers\n- name: team\n  description: null\n  source: https://heylinked.io/.well-known/oauth-protected-resource\n  note: Advertised in scopes_supported; not described on the developer reference.\n- name: compliance\n  description: null\n  source: https://heylinked.io/.well-known/oauth-protected-resource\n  note: Advertised in scopes_supported; not described on the developer reference.\n- name: phone\n  description: null\n  source: https://heylinked.io/.well-known/oauth-protected-resource\n  note: Advertised in scopes_supported; not described on the developer reference.\n- name: mail\n  description: null\n  source: https://heylinked.io/.well-known/oauth-protected-resource\n  note: Advertised in scopes_supported; not described on the developer reference.\nerror_on_missing_scope: 403 forbidden_scope\n"
source_yaml_url: https://artifacts.apis.io/heylinked-io/scopes/heylinked-io-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Lead Generation
- Sales
- Outbound
- Email Marketing
- B2B Data
- MCP
- Switzerland
token_bound: false
token_urls: []
---
