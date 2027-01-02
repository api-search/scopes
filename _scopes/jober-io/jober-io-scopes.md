---
authorization_urls: []
description: ''
docs: https://jober.io/developers/mcp/reference#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Jober (자버) Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Jober (자버) publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Jober (자버) API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Jober (자버)
provider_slug: jober-io
schemes: []
scope_count: 10
scope_names:
- openapi:document
- openapi:profile
- openapi:space
- openapi:sso
- campaign:read
- campaign:write
- contacts:write
- survey:write
- send:execute
- contacts:read
scopes:
- description: Send API (documents, sets, forms). The default scope of a new company key.
  flows: []
  scope: openapi:document
- description: Legacy v1 contacts OpenAPI. Reads moved to the Contacts API; create, update and delete still work on v1.
  flows: []
  scope: openapi:profile
- description: OpenAPI sub-space creation and manager invitation. Only owners or Jober admins can grant it. The reference is not public.
  flows: []
  scope: openapi:space
- description: OpenAPI login integration. Only owners or Jober admins can grant it. It cannot share a key with AI-agent scopes or contacts:read (400 J_41_25_1_3).
  flows: []
  scope: openapi:sso
- description: Read readiness, templates, campaigns, jobs, surveys and results (Free-form Send API, MCP).
  flows: []
  scope: campaign:read
- description: Create and update campaigns, answer questions and prepare reminders.
  flows: []
  scope: campaign:write
- description: Preview and commit campaign recipients.
  flows: []
  scope: contacts:write
- description: Set links, generate or select landing pages and surveys, and edit form style.
  flows: []
  scope: survey:write
- description: Test-send, prepare-send, submit-send and cancel scheduled sends.
  flows: []
  scope: send:execute
- description: Contacts API (GET /contact-views, GET /contacts). Only a manager with contact-view permission can issue or use it (403 J_41_26_3_1 otherwise).
  flows: []
  scope: contacts:read
slug: jober-io-scopes
source_filename: jober-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: searched

  source:

  - https://jober.io/developers

  - https://jober.io/developers/agent-api

  docs: https://jober.io/developers/mcp/reference#scopes

  scopes:

  - {name: ''openapi:document'', label: 문서 발송, description: ''Send API (documents, sets, forms). The default scope of a new company key.'', key_types: [company]}

  - {name: ''openapi:profile'', label: 연락처 관리, description: ''Legacy v1 contacts OpenAPI. Reads moved to the Contacts API; create, update and delete still work on v1.'', key_types: [company]}

  - {name: ''openapi:space'', label: 스페이스 생성, description: ''OpenAPI sub-space creation and manager invitation. Only owners or Jober admins can grant it. The reference is not public.'', key_types: [company]}

  - {name: ''openapi:sso'', label: 로그인 연동, description: ''OpenAPI login integration. Only owners or Jober admins can grant it. It cannot share a key with AI-agent scopes or contacts:read (400 J_41_25_1_3).'', key_types: [company]}

  - {name: ''campaign:read'', label: 발송 조회, description: ''Read readiness, templates, campaigns, jobs, surveys and results (Free-form Send API, MCP).'', key_types: [company, personal, oauth]}

  - {name: ''campaign:write'', label: 문구 작성, description: ''Create and update campaigns, answer questions and prepare reminders.'', key_types: [company, personal, oauth]}

  - {name: ''contacts:write'', label: 연락처 저장, description: ''Preview and commit campaign recipients.'', key_types: [company, personal, oauth]}

  - {name: ''survey:write'', label: 설문 작성과 모양 수정, description: ''Set links, generate or select landing pages and surveys, and edit form style.'', key_types: [company, personal, oauth]}

  - {name: ''send:execute'', label: ''메시지 발송(알림톡·이메일)'', description: ''Test-send, prepare-send, submit-send and cancel scheduled sends.'', key_types: [company, personal, oauth]}

  - {name: ''contacts:read'', label: 연락처 조회, description: ''Contacts API (GET /contact-views, GET /contacts). Only a manager with contact-view permission can issue or use it (403 J_41_26_3_1 otherwise).'', key_types: [company]}

  '
source_yaml_url: https://artifacts.apis.io/jober-io/scopes/jober-io-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Kakao Talk
- Alim Talk
- Messaging
- Email
- Electronic Contracts
- HR Management
- CRM
- MCP
- South Korea
token_bound: false
token_urls: []
---
