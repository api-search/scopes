---
api_specs:
- filename: ordan-io-agents-api-openapi.yml
  format: yaml
  label: ORDan Agents API
  slug: ordan-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-agents-api-openapi.yml
- filename: ordan-io-api-keys-api-openapi.yml
  format: yaml
  label: ORDan API keys API
  slug: ordan-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-api-keys-api-openapi.yml
- filename: ordan-io-approvals-api-openapi.yml
  format: yaml
  label: ORDan Approvals API
  slug: ordan-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-approvals-api-openapi.yml
- filename: ordan-io-auth-api-openapi.yml
  format: yaml
  label: ORDan Auth API
  slug: ordan-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-auth-api-openapi.yml
- filename: ordan-io-billing-api-openapi.yml
  format: yaml
  label: ORDan Billing API
  slug: ordan-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-billing-api-openapi.yml
- filename: ordan-io-calls-api-openapi.yml
  format: yaml
  label: ORDan Calls API
  slug: ordan-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-calls-api-openapi.yml
- filename: ordan-io-credentials-api-openapi.yml
  format: yaml
  label: ORDan Credentials API
  slug: ordan-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-credentials-api-openapi.yml
- filename: ordan-io-device-flow-api-openapi.yml
  format: yaml
  label: ORDan Device flow API
  slug: ordan-io-device-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-device-flow-api-openapi.yml
- filename: ordan-io-grants-api-openapi.yml
  format: yaml
  label: ORDan Grants API
  slug: ordan-io-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-grants-api-openapi.yml
- filename: ordan-io-lines-api-openapi.yml
  format: yaml
  label: ORDan Lines API
  slug: ordan-io-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-lines-api-openapi.yml
- filename: ordan-io-members-api-openapi.yml
  format: yaml
  label: ORDan Members API
  slug: ordan-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-members-api-openapi.yml
- filename: ordan-io-messages-api-openapi.yml
  format: yaml
  label: ORDan Messages API
  slug: ordan-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-messages-api-openapi.yml
- filename: ordan-io-messaging-registration-api-openapi.yml
  format: yaml
  label: ORDan Messaging registration API
  slug: ordan-io-messaging-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-messaging-registration-api-openapi.yml
- filename: ordan-io-organizations-api-openapi.yml
  format: yaml
  label: ORDan Organizations API
  slug: ordan-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-organizations-api-openapi.yml
- filename: ordan-io-policies-api-openapi.yml
  format: yaml
  label: ORDan Policies API
  slug: ordan-io-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-policies-api-openapi.yml
- filename: ordan-io-projects-api-openapi.yml
  format: yaml
  label: ORDan Projects API
  slug: ordan-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-projects-api-openapi.yml
- filename: ordan-io-purchases-api-openapi.yml
  format: yaml
  label: ORDan Purchases API
  slug: ordan-io-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-purchases-api-openapi.yml
- filename: ordan-io-usage-api-openapi.yml
  format: yaml
  label: ORDan Usage API
  slug: ordan-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-usage-api-openapi.yml
- filename: ordan-io-webhooks-api-openapi.yml
  format: yaml
  label: ORDan Webhooks API
  slug: ordan-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ordan-io/openapi/ordan-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://ordan.io/docs/mcp-hosted.md#oauth-scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ORDan Scopes
name_suffix: OAuth Scopes
note: An omitted OAuth scope defaults to ordan.read; unknown scopes are refused with invalid_scope.
oauth_evidence: true
overview: 'ORDan publishes 35 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ORDan API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ORDan
provider_slug: ordan-io
schemes: []
scope_count: 35
scope_names:
- ordan.read
- ordan.calls
- ordan.sms
- offline_access
- agents:read
- agents:write
- grants:read
- grants:write
- lines:read
- lines:write
- calls:read
- calls:write
- messages:read
- messages:write
- usage:read
- events:read
- webhooks:read
- webhooks:write
- purchases:read
- purchases:write
- device:authorize
- voice.outbound
- voice.inbound
- sms.send
- sms.receive
- numbers.provision
- numbers.release
- calls.transfer
- calls.hangup
- calls.record
- calls.dtmf
- purchases
- policy.check
- usage.read
- events.read
scopes:
- description: Read usage and events, and check policy; use alone for a read-only connector.
  flows: []
  scope: ordan.read
- description: Place calls in ORDan voice, speak and listen on them, send keypad tones and hang up, when hosted calling is available.
  flows: []
  scope: ordan.calls
- description: Send and read messages, when SMS is available.
  flows: []
  scope: ordan.sms
- description: Accepted for clients requesting refresh access; ORDan issues refresh tokens with its authorization-code flow.
  flows: []
  scope: offline_access
- description: ''
  flows: []
  scope: agents:read
- description: ''
  flows: []
  scope: agents:write
- description: ''
  flows: []
  scope: grants:read
- description: ''
  flows: []
  scope: grants:write
- description: ''
  flows: []
  scope: lines:read
- description: ''
  flows: []
  scope: lines:write
- description: ''
  flows: []
  scope: calls:read
- description: ''
  flows: []
  scope: calls:write
- description: ''
  flows: []
  scope: messages:read
- description: ''
  flows: []
  scope: messages:write
- description: ''
  flows: []
  scope: usage:read
- description: ''
  flows: []
  scope: events:read
- description: ''
  flows: []
  scope: webhooks:read
- description: ''
  flows: []
  scope: webhooks:write
- description: ''
  flows: []
  scope: purchases:read
- description: ''
  flows: []
  scope: purchases:write
- description: ''
  flows: []
  scope: device:authorize
- description: ''
  flows: []
  scope: voice.outbound
- description: ''
  flows: []
  scope: voice.inbound
- description: ''
  flows: []
  scope: sms.send
- description: ''
  flows: []
  scope: sms.receive
- description: ''
  flows: []
  scope: numbers.provision
- description: ''
  flows: []
  scope: numbers.release
- description: ''
  flows: []
  scope: calls.transfer
- description: ''
  flows: []
  scope: calls.hangup
- description: ''
  flows: []
  scope: calls.record
- description: ''
  flows: []
  scope: calls.dtmf
- description: ''
  flows: []
  scope: purchases
- description: ''
  flows: []
  scope: policy.check
- description: ''
  flows: []
  scope: usage.read
- description: ''
  flows: []
  scope: events.read
slug: ordan-io-scopes
source_filename: ordan-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: ORDan OAuth scopes and permissions\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://ordan.io/docs/mcp-hosted.md\ndocs: https://ordan.io/docs/mcp-hosted.md#oauth-scopes\nscopes:\n- name: ordan.read\n  description: Read usage and events, and check policy; use alone for a read-only connector.\n  kind: oauth\n- name: ordan.calls\n  description: Place calls in ORDan voice, speak and listen on them, send keypad tones and hang up, when hosted calling is available.\n  kind: oauth\n- name: ordan.sms\n  description: Send and read messages, when SMS is available.\n  kind: oauth\n- name: offline_access\n  description: Accepted for clients requesting refresh access; ORDan issues refresh tokens with its authorization-code flow.\n  kind: oauth\n- name: agents:read\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: agents:write\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: grants:read\n  kind: project-key\n \
  \ source: https://ordan.io/docs/authentication.md\n- name: grants:write\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: lines:read\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: lines:write\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: calls:read\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: calls:write\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: messages:read\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: messages:write\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: usage:read\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: events:read\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: webhooks:read\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: webhooks:write\n\
  \  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: purchases:read\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: purchases:write\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: device:authorize\n  kind: project-key\n  source: https://ordan.io/docs/authentication.md\n- name: voice.outbound\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: voice.inbound\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: sms.send\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: sms.receive\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: numbers.provision\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: numbers.release\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: calls.transfer\n  kind: agent-capability\n\
  \  source: https://ordan.io/docs/authentication.md\n- name: calls.hangup\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: calls.record\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: calls.dtmf\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: purchases\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: policy.check\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: usage.read\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\n- name: events.read\n  kind: agent-capability\n  source: https://ordan.io/docs/authentication.md\nnote: An omitted OAuth scope defaults to ordan.read; unknown scopes are refused with invalid_scope.\n"
source_yaml_url: https://artifacts.apis.io/ordan-io/scopes/ordan-io-scopes.yml
summary_line: 35 scopes
tags:
- Company
- AI Agents
- Telephony
- Voice
- SMS
- Phone Numbers
- MCP
- Communications
token_bound: false
token_urls: []
---
