---
api_specs:
- filename: substrateai-com-eligibility-checks-api-openapi.yml
  format: yaml
  label: Substrate AI Eligibility Checks API
  slug: substrateai-com-eligibility-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-eligibility-checks-api-openapi.yml
- filename: substrateai-com-encounters-api-openapi.yml
  format: yaml
  label: Substrate AI Encounters API
  slug: substrateai-com-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-encounters-api-openapi.yml
- filename: substrateai-com-prescreens-api-openapi.yml
  format: yaml
  label: Substrate AI Prescreens API
  slug: substrateai-com-prescreens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-prescreens-api-openapi.yml
- filename: substrateai-com-webhook-settings-api-openapi.yml
  format: yaml
  label: Substrate AI Webhook Settings API
  slug: substrateai-com-webhook-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/substrateai-com/openapi/substrateai-com-webhook-settings-api-openapi.yml
authorization_urls:
- https://app.substrateai.com/oauth/authorize
description: ''
docs: https://docs.substrateai.com/mcp/claim-status/
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Substrate AI Scopes
name_suffix: OAuth Scopes
note: claim_status:* scopes are not in the OpenAPI; they are advertised by the authorization server metadata, poppy.json and the Claim Status MCP protected-resource document, and are required by the Claim Status MCP (WWW-Authenticate scope="claim_status:submit claim_status:read").
oauth_evidence: true
overview: 'Substrate AI publishes 7 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Substrate AI API on a user''s behalf.


  Tokens are issued from https://app.substrateai.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Substrate AI
provider_slug: substrateai-com
schemes:
- description: 'Account access for Personal Agents (Personal Agent Protocol) and other OAuth clients,

    issued by `https://app.substrateai.com`. Personal Agents sign in once without `resource`

    and send the default access token here with their `Poppy-Session` header. Each operation

    lists the scope it needs; a write scope includes its read scope.'
  flows:
  - authorizationUrl: https://app.substrateai.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://app.substrateai.com/oauth/token
  name: oauth2
  source: openapi/substrateai-com-openapi.yml
scope_count: 7
scope_names:
- eligibility:read
- encounters:read
- encounters:write
- prescreens:read
- prescreens:write
- claim_status:read
- claim_status:submit
scopes:
- description: See eligibility check results, including member and coverage details. Needed to look up an eligibility check.
  flows:
  - authorizationCode
  scope: eligibility:read
- description: See your organization's encounters, claims, and their processing results, including patient details. Needed to look up an encounter or claim.
  flows:
  - authorizationCode
  scope: encounters:read
- description: Submit encounters and start encounter actions, which begin payer workflows that can't be undone. Includes everything encounters:read allows. Needed to add a new encounter or run an action on one.
  flows:
  - authorizationCode
  scope: encounters:write
- description: See pre-visit coverage prescreens and their results, including patient details. Needed to look up a prescreen.
  flows:
  - authorizationCode
  scope: prescreens:read
- description: Create pre-visit coverage prescreens for scheduled orders. Creates records that can't be undone, and includes everything prescreens:read allows. Needed to predict whether a planned visit will be covered.
  flows:
  - authorizationCode
  scope: prescreens:write
- description: See the status and results of claim status checks your organization has run, including patient and claim details. Needed to look up an existing claim status check.
  flows:
  - authorizationCode
  scope: claim_status:read
- description: Start claim status checks with payers for your organization's claims. Creates encounter records that can't be undone, and includes reading their results. Needed to check the status of a claim.
  flows:
  - authorizationCode
  scope: claim_status:submit
slug: substrateai-com-scopes
source_filename: substrateai-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.substrateai.com/.well-known/poppy.json\nschemes:\n- name: oauth2\n  source: openapi/substrateai-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.substrateai.com/oauth/authorize\n    tokenUrl: https://app.substrateai.com/oauth/token\n  description: 'Account access for Personal Agents (Personal Agent Protocol) and other OAuth clients,\n\n    issued by `https://app.substrateai.com`. Personal Agents sign in once without `resource`\n\n    and send the default access token here with their `Poppy-Session` header. Each operation\n\n    lists the scope it needs; a write scope includes its read scope.'\nscopes:\n- scope: eligibility:read\n  description: See eligibility check results, including member and coverage details. Needed to look up\n    an eligibility check.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/substrateai-com-openapi.yml\n- scope: encounters:read\n  description:\
  \ See your organization's encounters, claims, and their processing results, including patient\n    details. Needed to look up an encounter or claim.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/substrateai-com-openapi.yml\n- scope: encounters:write\n  description: Submit encounters and start encounter actions, which begin payer workflows that can't be\n    undone. Includes everything encounters:read allows. Needed to add a new encounter or run an action\n    on one.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/substrateai-com-openapi.yml\n- scope: prescreens:read\n  description: See pre-visit coverage prescreens and their results, including patient details. Needed\n    to look up a prescreen.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/substrateai-com-openapi.yml\n- scope: prescreens:write\n  description: Create pre-visit coverage prescreens for scheduled orders. Creates records that can't be\n    undone, and includes everything prescreens:read allows.\
  \ Needed to predict whether a planned visit\n    will be covered.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/substrateai-com-openapi.yml\n- scope: claim_status:read\n  description: See the status and results of claim status checks your organization has run, including\n    patient and claim details. Needed to look up an existing claim status check.\n  flows:\n  - authorizationCode\n  sources:\n  - https://www.substrateai.com/.well-known/poppy.json\n  - https://mcp.substrateai.com/.well-known/oauth-protected-resource/claim-status\n  resource: https://mcp.substrateai.com/claim-status\n- scope: claim_status:submit\n  description: Start claim status checks with payers for your organization's claims. Creates encounter\n    records that can't be undone, and includes reading their results. Needed to check the status of a\n    claim.\n  flows:\n  - authorizationCode\n  sources:\n  - https://www.substrateai.com/.well-known/poppy.json\n  - https://mcp.substrateai.com/.well-known/oauth-protected-resource/claim-status\n\
  \  resource: https://mcp.substrateai.com/claim-status\ndocs: https://docs.substrateai.com/mcp/claim-status/\nalso_checked:\n- https://app.substrateai.com/.well-known/oauth-authorization-server\n- https://mcp.substrateai.com/.well-known/oauth-protected-resource/claim-status\n- openapi/substrateai-com-openapi.yml\nnote: claim_status:* scopes are not in the OpenAPI; they are advertised by the authorization server metadata,\n  poppy.json and the Claim Status MCP protected-resource document, and are required by the Claim Status\n  MCP (WWW-Authenticate scope=\"claim_status:submit claim_status:read\").\n"
source_yaml_url: https://artifacts.apis.io/substrateai-com/scopes/substrateai-com-scopes.yml
summary_line: 7 scopes · authorizationCode
tags:
- Healthcare
- Revenue Cycle Management
- Claims
- Eligibility
- Payers
- MCP
- A2A
- Agent-Native
- AI Agents
- Webhook
token_bound: false
token_urls:
- https://app.substrateai.com/oauth/token
---
