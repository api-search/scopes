---
api_specs:
- filename: apier-no-account-api-openapi.yml
  format: yaml
  label: Apier.no Account API
  slug: apier-no-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-account-api-openapi.yml
- filename: apier-no-brreg-api-openapi.yml
  format: yaml
  label: Apier.no Brreg API
  slug: apier-no-brreg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-brreg-api-openapi.yml
- filename: apier-no-changes-api-openapi.yml
  format: yaml
  label: Apier.no Changes API
  slug: apier-no-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-changes-api-openapi.yml
- filename: apier-no-company-api-openapi.yml
  format: yaml
  label: Apier.no Company API
  slug: apier-no-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-company-api-openapi.yml
- filename: apier-no-discovery-api-openapi.yml
  format: yaml
  label: Apier.no Discovery API
  slug: apier-no-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-discovery-api-openapi.yml
- filename: apier-no-infrastructure-api-openapi.yml
  format: yaml
  label: Apier.no Infrastructure API
  slug: apier-no-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-infrastructure-api-openapi.yml
- filename: apier-no-knowledge-api-openapi.yml
  format: yaml
  label: Apier.no Knowledge API
  slug: apier-no-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-knowledge-api-openapi.yml
- filename: apier-no-privacy-api-openapi.yml
  format: yaml
  label: Apier.no Privacy API
  slug: apier-no-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-privacy-api-openapi.yml
- filename: apier-no-public-api-openapi.yml
  format: yaml
  label: Apier.no Public API
  slug: apier-no-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-public-api-openapi.yml
- filename: apier-no-sandbox-api-openapi.yml
  format: yaml
  label: Apier.no Sandbox API
  slug: apier-no-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-sandbox-api-openapi.yml
- filename: apier-no-subscriptions-api-openapi.yml
  format: yaml
  label: Apier.no Subscriptions API
  slug: apier-no-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-subscriptions-api-openapi.yml
- filename: apier-no-auth-gateway-api-openapi.yml
  format: yaml
  label: Apier.no Auth Gateway API
  slug: apier-no-auth-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-auth-gateway-api-openapi.yml
- filename: apier-no-actions-api-openapi.yml
  format: yaml
  label: Apier Actions API
  slug: apier-no-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-actions-api-openapi.yml
- filename: apier-no-admin-api-openapi.yml
  format: yaml
  label: Apier Admin API
  slug: apier-no-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-admin-api-openapi.yml
- filename: apier-no-altinn-api-openapi.yml
  format: yaml
  label: Apier Altinn API
  slug: apier-no-altinn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-altinn-api-openapi.yml
- filename: apier-no-fullmakt-api-openapi.yml
  format: yaml
  label: Apier Fullmakt API
  slug: apier-no-fullmakt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apier-no/openapi/apier-no-fullmakt-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.apier.no/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Apier Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Apier publishes 15 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Apier API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Apier
provider_slug: apier-no
schemes: []
scope_count: 15
scope_names:
- read:brreg
- read:digdir
- read:norgesbank
- read:changes
- read:audit
- read:actions
- read:rulebook
- subscribe:webhooks
- admin:keys
- read:credits
- read:pricing
- read:onboarding
- read:receipts
- read:altinn
- fullmakt:write
scopes:
- description: Brreg company data
  flows: []
  scope: read:brreg
- description: DigDir policies
  flows: []
  scope: read:digdir
- description: Norges Bank rates
  flows: []
  scope: read:norgesbank
- description: change archive
  flows: []
  scope: read:changes
- description: own consumer-scoped audit trail
  flows: []
  scope: read:audit
- description: kept on the vocabulary; the filing routes it gated answer 410
  flows: []
  scope: read:actions
- description: rule-engine reads
  flows: []
  scope: read:rulebook
- description: webhook subscriptions
  flows: []
  scope: subscribe:webhooks
- description: manage own keys
  flows: []
  scope: admin:keys
- description: MCP data-domain scope, not individually assignable (satisfied by read:*)
  flows: []
  scope: read:credits
- description: MCP data-domain scope, not individually assignable (satisfied by read:*)
  flows: []
  scope: read:pricing
- description: MCP data-domain scope, not individually assignable (satisfied by read:*)
  flows: []
  scope: read:onboarding
- description: MCP data-domain scope, not individually assignable (satisfied by read:*)
  flows: []
  scope: read:receipts
- description: 'Withdrawn: no longer issued; routes it gated answer 410 CAPABILITY_WITHDRAWN'
  flows: []
  scope: read:altinn
- description: 'Withdrawn: no longer issued; routes it gated answer 410 CAPABILITY_WITHDRAWN'
  flows: []
  scope: fullmakt:write
slug: apier-no-scopes
source_filename: apier-no-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: searched\nsource: https://www.apier.no/llms.txt\ndocs: https://www.apier.no/docs/authentication\nscopes:\n- name: read:brreg\n  description: Brreg company data\n  assignable: true\n- name: read:digdir\n  description: DigDir policies\n  assignable: true\n- name: read:norgesbank\n  description: Norges Bank rates\n  assignable: true\n- name: read:changes\n  description: change archive\n  assignable: true\n- name: read:audit\n  description: own consumer-scoped audit trail\n  assignable: true\n- name: read:actions\n  description: kept on the vocabulary; the filing routes it gated answer 410\n  assignable: true\n- name: read:rulebook\n  description: rule-engine reads\n  assignable: true\n- name: subscribe:webhooks\n  description: webhook subscriptions\n  assignable: true\n- name: admin:keys\n  description: manage own keys\n  assignable: true\n- name: read:credits\n  description: MCP data-domain scope, not individually assignable (satisfied by read:*)\n\
  \  assignable: false\n- name: read:pricing\n  description: MCP data-domain scope, not individually assignable (satisfied by read:*)\n  assignable: false\n- name: read:onboarding\n  description: MCP data-domain scope, not individually assignable (satisfied by read:*)\n  assignable: false\n- name: read:receipts\n  description: MCP data-domain scope, not individually assignable (satisfied by read:*)\n  assignable: false\n- name: read:altinn\n  description: 'Withdrawn: no longer issued; routes it gated answer 410 CAPABILITY_WITHDRAWN'\n  withdrawn: true\n- name: fullmakt:write\n  description: 'Withdrawn: no longer issued; routes it gated answer 410 CAPABILITY_WITHDRAWN'\n  withdrawn: true\nreserved:\n- write:*\n- act:*\n- delegate:*\noauth:\n  version: OAuth 2.1\n  use: Hosted MCP connectors that cannot set an Authorization header (e.g. Claude.ai, ChatGPT web connectors); an accepted access token maps to one dedicated Apier API key approved at /oauth/consent, whose scopes govern the call.\
  \ OAuth scopes cover identity only; no Apier permission scope appears in scopes_supported.\n  protected_resource_metadata: https://www.apier.no/.well-known/oauth-protected-resource/api/mcp\n"
source_yaml_url: https://artifacts.apis.io/apier-no/scopes/apier-no-scopes.yml
summary_line: 15 scopes
tags:
- Norwegian
- Company Data
- MCP
- Verification
- Norwegian company data
- Signing authority
- AI Agents
- KYBA
token_bound: false
token_urls: []
---
