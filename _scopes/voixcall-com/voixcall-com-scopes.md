---
api_specs:
- filename: voixcall-com-account-api-openapi.yml
  format: yaml
  label: VoixCall Account API
  slug: voixcall-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-account-api-openapi.yml
- filename: voixcall-com-calls-api-openapi.yml
  format: yaml
  label: VoixCall Calls API
  slug: voixcall-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-calls-api-openapi.yml
- filename: voixcall-com-contacts-api-openapi.yml
  format: yaml
  label: VoixCall Contacts API
  slug: voixcall-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-contacts-api-openapi.yml
- filename: voixcall-com-credits-api-openapi.yml
  format: yaml
  label: VoixCall Credits API
  slug: voixcall-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-credits-api-openapi.yml
- filename: voixcall-com-messages-api-openapi.yml
  format: yaml
  label: VoixCall Messages API
  slug: voixcall-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-messages-api-openapi.yml
- filename: voixcall-com-numbers-api-openapi.yml
  format: yaml
  label: VoixCall Numbers API
  slug: voixcall-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-numbers-api-openapi.yml
- filename: voixcall-com-rates-api-openapi.yml
  format: yaml
  label: VoixCall Rates API
  slug: voixcall-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-rates-api-openapi.yml
- filename: voixcall-com-sign-up-api-openapi.yml
  format: yaml
  label: VoixCall Sign up API
  slug: voixcall-com-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-sign-up-api-openapi.yml
- filename: voixcall-com-transcripts-api-openapi.yml
  format: yaml
  label: VoixCall Transcripts API
  slug: voixcall-com-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voixcall-com/openapi/voixcall-com-transcripts-api-openapi.yml
authorization_urls:
- https://api.voixcall.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: VoixCall Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'VoixCall publishes 13 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the VoixCall API on a user''s behalf.


  Tokens are issued from https://api.voixcall.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: VoixCall
provider_slug: voixcall-com
schemes:
- description: OAuth 2.1 authorization code with PKCE (S256). Public clients register by Client ID Metadata Document or Dynamic Client Registration.
  flows:
  - authorizationUrl: https://api.voixcall.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.voixcall.com/oauth/token
  name: oauth2
  source: openapi/voixcall-com-openapi.yml
scope_count: 13
scope_names:
- calls:place
- calls:read
- contacts:read
- credits:read
- messages:history
- messages:read
- messages:send
- numbers:manage
- numbers:read
- rates:read
- transcripts:read
- voice:manage
- webhooks:manage
scopes:
- description: Place calls that ring your phone and are charged to your balance
  flows:
  - authorizationCode
  scope: calls:place
- description: 'See your calls: numbers, times and cost'
  flows:
  - authorizationCode
  scope: calls:read
- description: Search your contacts and show contact names on your calls
  flows:
  - authorizationCode
  scope: contacts:read
- description: See your credit balance and history
  flows:
  - authorizationCode
  scope: credits:read
- description: Read all text messages on numbers you opt in
  flows:
  - authorizationCode
  scope: messages:history
- description: Read text messages received in the last 10 minutes on numbers you opt in, including login codes
  flows:
  - authorizationCode
  scope: messages:read
- description: Send text messages from your VoixCall numbers, charged to your balance
  flows:
  - authorizationCode
  scope: messages:send
- description: Buy and release VoixCall numbers and manage who can reach them
  flows:
  - authorizationCode
  scope: numbers:manage
- description: See your VoixCall numbers
  flows:
  - authorizationCode
  scope: numbers:read
- description: Look up what a call costs
  flows:
  - authorizationCode
  scope: rates:read
- description: Read summaries and transcripts of your recorded calls
  flows:
  - authorizationCode
  scope: transcripts:read
- description: Configure AI voice agents and place paid AI calls on your behalf
  flows:
  - authorizationCode
  scope: voice:manage
- description: Manage webhook endpoints
  flows:
  - authorizationCode
  scope: webhooks:manage
slug: voixcall-com-scopes
source_filename: voixcall-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/voixcall-com-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/voixcall-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.voixcall.com/oauth/authorize\n    tokenUrl: https://api.voixcall.com/oauth/token\n  description: OAuth 2.1 authorization code with PKCE (S256). Public clients register by Client\n    ID Metadata Document or Dynamic Client Registration.\nscopes:\n- scope: calls:place\n  description: Place calls that ring your phone and are charged to your balance\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: calls:read\n  description: 'See your calls: numbers, times and cost'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: contacts:read\n  description: Search your contacts and show contact names on your calls\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n\
  - scope: credits:read\n  description: See your credit balance and history\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: messages:history\n  description: Read all text messages on numbers you opt in\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: messages:read\n  description: Read text messages received in the last 10 minutes on numbers you opt in, including\n    login codes\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: messages:send\n  description: Send text messages from your VoixCall numbers, charged to your balance\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: numbers:manage\n  description: Buy and release VoixCall numbers and manage who can reach them\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: numbers:read\n  description: See your VoixCall numbers\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: rates:read\n  description: Look up what a call costs\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: transcripts:read\n  description: Read summaries and transcripts of your recorded calls\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: voice:manage\n  description: Configure AI voice agents and place paid AI calls on your behalf\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n- scope: webhooks:manage\n  description: Manage webhook endpoints\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/voixcall-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/voixcall-com/scopes/voixcall-com-scopes.yml
summary_line: 13 scopes · authorizationCode
tags:
- Company
- Telephony
- International Calls
- Software-as-a-Service
- Communications
token_bound: false
token_urls:
- https://api.voixcall.com/oauth/token
---
