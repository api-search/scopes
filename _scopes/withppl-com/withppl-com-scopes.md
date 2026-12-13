---
api_specs:
- filename: withppl-com-account-api-openapi.yml
  format: yaml
  label: ppl Account API
  slug: withppl-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-account-api-openapi.yml
- filename: withppl-com-agent-api-openapi.yml
  format: yaml
  label: ppl Agent API
  slug: withppl-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-agent-api-openapi.yml
- filename: withppl-com-connect-api-openapi.yml
  format: yaml
  label: ppl Connect API
  slug: withppl-com-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-connect-api-openapi.yml
- filename: withppl-com-contacts-api-openapi.yml
  format: yaml
  label: ppl Contacts API
  slug: withppl-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-contacts-api-openapi.yml
- filename: withppl-com-interactions-api-openapi.yml
  format: yaml
  label: ppl Interactions API
  slug: withppl-com-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-interactions-api-openapi.yml
- filename: withppl-com-journal-api-openapi.yml
  format: yaml
  label: ppl Journal API
  slug: withppl-com-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-journal-api-openapi.yml
- filename: withppl-com-notes-api-openapi.yml
  format: yaml
  label: ppl Notes API
  slug: withppl-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-notes-api-openapi.yml
- filename: withppl-com-reminders-api-openapi.yml
  format: yaml
  label: ppl Reminders API
  slug: withppl-com-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-reminders-api-openapi.yml
- filename: withppl-com-search-api-openapi.yml
  format: yaml
  label: ppl Search API
  slug: withppl-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-search-api-openapi.yml
- filename: withppl-com-tasks-api-openapi.yml
  format: yaml
  label: ppl Tasks API
  slug: withppl-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-tasks-api-openapi.yml
- filename: withppl-com-webhooks-api-openapi.yml
  format: yaml
  label: ppl Webhooks API
  slug: withppl-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/withppl-com/openapi/withppl-com-webhooks-api-openapi.yml
authorization_urls:
- https://withppl.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: ppl Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ppl publishes 13 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the ppl API on a user''s behalf.


  Tokens are issued from https://withppl.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ppl
provider_slug: withppl-com
schemes:
- flows:
  - authorizationUrl: https://withppl.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://withppl.com/oauth/token
  name: oauth2
  source: openapi/openapi.json
- flows:
  - authorizationUrl: https://withppl.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://withppl.com/oauth/token
  name: oauth2
  source: openapi/withppl-com-openapi.json
scope_count: 13
scope_names:
- agent:actions
- agent:briefing
- agent:search
- circles:read
- circles:write
- message:read
- message:send
- read:contacts
- read:journal
- read:tasks
- write:contacts
- write:journal
- write:tasks
scopes:
- description: ppl scope
  flows:
  - authorizationCode
  scope: agent:actions
- description: ppl scope
  flows:
  - authorizationCode
  scope: agent:briefing
- description: ppl scope
  flows:
  - authorizationCode
  scope: agent:search
- description: ppl scope
  flows:
  - authorizationCode
  scope: circles:read
- description: ppl scope
  flows:
  - authorizationCode
  scope: circles:write
- description: ppl scope
  flows:
  - authorizationCode
  scope: message:read
- description: ppl scope
  flows:
  - authorizationCode
  scope: message:send
- description: ppl scope
  flows:
  - authorizationCode
  scope: read:contacts
- description: ppl scope
  flows:
  - authorizationCode
  scope: read:journal
- description: ppl scope
  flows:
  - authorizationCode
  scope: read:tasks
- description: ppl scope
  flows:
  - authorizationCode
  scope: write:contacts
- description: ppl scope
  flows:
  - authorizationCode
  scope: write:journal
- description: ppl scope
  flows:
  - authorizationCode
  scope: write:tasks
slug: withppl-com-scopes
source_filename: withppl-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/openapi.json, openapi/withppl-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://withppl.com/oauth/authorize\n    tokenUrl: https://withppl.com/oauth/token\n- name: oauth2\n  source: openapi/withppl-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://withppl.com/oauth/authorize\n    tokenUrl: https://withppl.com/oauth/token\nscopes:\n- scope: agent:actions\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: agent:briefing\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: agent:search\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n\
  - scope: circles:read\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: circles:write\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: message:read\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: message:send\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: read:contacts\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: read:journal\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: read:tasks\n  description: ppl scope\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: write:contacts\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: write:journal\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n- scope: write:tasks\n  description: ppl scope\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/openapi.json\n  - openapi/withppl-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/withppl-com/scopes/withppl-com-scopes.yml
summary_line: 13 scopes · authorizationCode
tags:
- Personal CRM
- AI Integration
- Contacts Management
- Privacy Focus
- Beta
token_bound: false
token_urls:
- https://withppl.com/oauth/token
---
