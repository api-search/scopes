---
api_specs:
- filename: ez-texting-blocks-api-openapi.yml
  format: yaml
  label: EZ Texting Blocks API
  slug: ez-texting-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-blocks-api-openapi.yml
- filename: ez-texting-contact-fields-api-openapi.yml
  format: yaml
  label: EZ Texting Contact Fields API
  slug: ez-texting-contact-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-contact-fields-api-openapi.yml
- filename: ez-texting-contact-groups-api-openapi.yml
  format: yaml
  label: EZ Texting Contact Groups API
  slug: ez-texting-contact-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-contact-groups-api-openapi.yml
- filename: ez-texting-contacts-api-openapi.yml
  format: yaml
  label: EZ Texting Contacts API
  slug: ez-texting-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-contacts-api-openapi.yml
- filename: ez-texting-conversations-api-openapi.yml
  format: yaml
  label: EZ Texting Conversations API
  slug: ez-texting-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-conversations-api-openapi.yml
- filename: ez-texting-credits-api-openapi.yml
  format: yaml
  label: EZ Texting Credits API
  slug: ez-texting-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-credits-api-openapi.yml
- filename: ez-texting-keywords-api-openapi.yml
  format: yaml
  label: EZ Texting Keywords API
  slug: ez-texting-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-keywords-api-openapi.yml
- filename: ez-texting-media-files-api-openapi.yml
  format: yaml
  label: EZ Texting Media Files API
  slug: ez-texting-media-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-media-files-api-openapi.yml
- filename: ez-texting-message-reports-api-openapi.yml
  format: yaml
  label: EZ Texting Message Reports API
  slug: ez-texting-message-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-message-reports-api-openapi.yml
- filename: ez-texting-message-templates-api-openapi.yml
  format: yaml
  label: EZ Texting Message Templates API
  slug: ez-texting-message-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-message-templates-api-openapi.yml
- filename: ez-texting-messages-api-openapi.yml
  format: yaml
  label: EZ Texting Messages API
  slug: ez-texting-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-messages-api-openapi.yml
- filename: ez-texting-tokens-api-openapi.yml
  format: yaml
  label: EZ Texting Tokens API
  slug: ez-texting-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-tokens-api-openapi.yml
- filename: ez-texting-webhooks-api-openapi.yml
  format: yaml
  label: EZ Texting Webhooks API
  slug: ez-texting-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- password
kind: oauth-scopes
layout: scope
method: derived
name: EZ Texting Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'EZ Texting publishes 2 OAuth 2.0 scopes via the password flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the EZ Texting API on a user''s behalf.


  Tokens are issued from http://nova-app.stg0.cf.wtf/oauth_token/generate/swagger.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EZ Texting
provider_slug: ez-texting
schemes:
- flows:
  - flow: password
    tokenUrl: http://nova-app.stg0.cf.wtf/oauth_token/generate/swagger
  name: oauth_auth
  source: openapi/ez-texting-eztexting-api-openapi.yml
scope_count: 2
scope_names:
- read
- write
scopes:
- description: ''
  flows:
  - password
  scope: read
- description: ''
  flows:
  - password
  scope: write
slug: ez-texting-scopes
source_filename: ez-texting-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: derived\nsource: openapi/ez-texting-eztexting-api-openapi.yml\nschemes:\n- name: oauth_auth\n  source: openapi/ez-texting-eztexting-api-openapi.yml\n  flows:\n  - flow: password\n    tokenUrl: http://nova-app.stg0.cf.wtf/oauth_token/generate/swagger\nscopes:\n- scope: read\n  flows:\n  - password\n  sources:\n  - openapi/ez-texting-eztexting-api-openapi.yml\n- scope: write\n  flows:\n  - password\n  sources:\n  - openapi/ez-texting-eztexting-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/ez-texting/scopes/ez-texting-scopes.yml
summary_line: 2 scopes · password
tags:
- SMS
- Marketing
- Communications
- Automation
token_bound: false
token_urls:
- http://nova-app.stg0.cf.wtf/oauth_token/generate/swagger
---
