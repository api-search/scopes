---
api_specs:
- filename: boya-openapi-generated.yml
  format: yaml
  label: Boya API
  slug: boya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boya/openapi/_ae-authored/boya-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Boya Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Boya publishes 19 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Boya API on a user''s behalf.


  Tokens are issued from https://sandbox.api.boyahq.com/v2/oauth/token (sandbox) or https://api.boyahq.com/v2/oauth/token (production).


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Boya
provider_slug: boya
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://sandbox.api.boyahq.com/v2/oauth/token (sandbox) or https://api.boyahq.com/v2/oauth/token (production)
  name: OAuth2_Client_Credentials
  source: openapi/boya-openapi-generated.yml
scope_count: 19
scope_names:
- accounts:read
- cards:write
- categories:read
- categories:write
- employees:read
- employees:write
- expenses:read
- expenses:write
- fx:read
- fx:write
- payments:auto
- payments:read
- payments:write
- tags:read
- tags:write
- teams:read
- teams:write
- transactions:read
- webhooks:manage
scopes:
- description: ''
  flows:
  - clientCredentials
  scope: accounts:read
- description: ''
  flows:
  - clientCredentials
  scope: cards:write
- description: ''
  flows:
  - clientCredentials
  scope: categories:read
- description: ''
  flows:
  - clientCredentials
  scope: categories:write
- description: ''
  flows:
  - clientCredentials
  scope: employees:read
- description: ''
  flows:
  - clientCredentials
  scope: employees:write
- description: ''
  flows:
  - clientCredentials
  scope: expenses:read
- description: ''
  flows:
  - clientCredentials
  scope: expenses:write
- description: ''
  flows:
  - clientCredentials
  scope: fx:read
- description: ''
  flows:
  - clientCredentials
  scope: fx:write
- description: ''
  flows:
  - clientCredentials
  scope: payments:auto
- description: ''
  flows:
  - clientCredentials
  scope: payments:read
- description: ''
  flows:
  - clientCredentials
  scope: payments:write
- description: ''
  flows:
  - clientCredentials
  scope: tags:read
- description: ''
  flows:
  - clientCredentials
  scope: tags:write
- description: ''
  flows:
  - clientCredentials
  scope: teams:read
- description: ''
  flows:
  - clientCredentials
  scope: teams:write
- description: ''
  flows:
  - clientCredentials
  scope: transactions:read
- description: ''
  flows:
  - clientCredentials
  scope: webhooks:manage
slug: boya-scopes
source_filename: boya-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/boya-openapi-generated.yml\nschemes:\n- name: OAuth2_Client_Credentials\n  source: openapi/boya-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://sandbox.api.boyahq.com/v2/oauth/token (sandbox) or https://api.boyahq.com/v2/oauth/token\n      (production)\nscopes:\n- scope: accounts:read\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: cards:write\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: categories:read\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: categories:write\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: employees:read\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: employees:write\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n\
  - scope: expenses:read\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: expenses:write\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: fx:read\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: fx:write\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: payments:auto\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: payments:read\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: payments:write\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: tags:read\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: tags:write\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: teams:read\n  flows:\n  -\
  \ clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: teams:write\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: transactions:read\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n- scope: webhooks:manage\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/boya-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/boya/scopes/boya-scopes.yml
summary_line: 19 scopes · clientCredentials
tags:
- Fintech
- Banking
- Payments
- Payroll
- Expense Management
- Working Capital
token_bound: false
token_urls:
- https://sandbox.api.boyahq.com/v2/oauth/token (sandbox) or https://api.boyahq.com/v2/oauth/token (production)
---
