---
api_specs:
- filename: getminds-agent-runs-api-openapi.yml
  format: yaml
  label: Minds Agent Runs API
  slug: getminds-agent-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-agent-runs-api-openapi.yml
- filename: getminds-api-keys-api-openapi.yml
  format: yaml
  label: Minds API Keys API
  slug: getminds-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-api-keys-api-openapi.yml
- filename: getminds-audiences-api-openapi.yml
  format: yaml
  label: Minds Audiences API
  slug: getminds-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-audiences-api-openapi.yml
- filename: getminds-auth-api-openapi.yml
  format: yaml
  label: Minds Auth API
  slug: getminds-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-auth-api-openapi.yml
- filename: getminds-chat-api-openapi.yml
  format: yaml
  label: Minds Chat API
  slug: getminds-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-chat-api-openapi.yml
- filename: getminds-knowledge-api-openapi.yml
  format: yaml
  label: Minds Knowledge API
  slug: getminds-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-knowledge-api-openapi.yml
- filename: getminds-meta-api-openapi.yml
  format: yaml
  label: Minds Meta API
  slug: getminds-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-meta-api-openapi.yml
- filename: getminds-minds-api-openapi.yml
  format: yaml
  label: Minds Minds API
  slug: getminds-minds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-minds-api-openapi.yml
- filename: getminds-models-api-openapi.yml
  format: yaml
  label: Minds Models API
  slug: getminds-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-models-api-openapi.yml
- filename: getminds-research-api-openapi.yml
  format: yaml
  label: Minds Research API
  slug: getminds-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-research-api-openapi.yml
- filename: getminds-studies-api-openapi.yml
  format: yaml
  label: Minds Studies API
  slug: getminds-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-studies-api-openapi.yml
- filename: getminds-study-drafts-api-openapi.yml
  format: yaml
  label: Minds Study Drafts API
  slug: getminds-study-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-study-drafts-api-openapi.yml
- filename: getminds-study-runs-api-openapi.yml
  format: yaml
  label: Minds Study Runs API
  slug: getminds-study-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-study-runs-api-openapi.yml
- filename: getminds-study-templates-api-openapi.yml
  format: yaml
  label: Minds Study Templates API
  slug: getminds-study-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-study-templates-api-openapi.yml
- filename: getminds-acp-api-openapi.yml
  format: yaml
  label: Minds ACP API
  slug: getminds-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-acp-api-openapi.yml
- filename: getminds-billing-api-openapi.yml
  format: yaml
  label: Minds Billing API
  slug: getminds-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-billing-api-openapi.yml
- filename: getminds-events-api-openapi.yml
  format: yaml
  label: Minds Events API
  slug: getminds-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-events-api-openapi.yml
- filename: getminds-integrations-api-openapi.yml
  format: yaml
  label: Minds Integrations API
  slug: getminds-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-integrations-api-openapi.yml
- filename: getminds-support-api-openapi.yml
  format: yaml
  label: Minds Support API
  slug: getminds-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-support-api-openapi.yml
- filename: getminds-uploads-api-openapi.yml
  format: yaml
  label: Minds Uploads API
  slug: getminds-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getminds/openapi/getminds-uploads-api-openapi.yml
authorization_urls: []
description: ''
docs: https://getminds.ai/mcp/setup
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Minds Scopes
name_suffix: OAuth Scopes
note: OAuth scopes apply to the Minds MCP server (protected resource https://getminds.ai/mcp). The REST v1 API authenticates with a personal API key and declares no oauth2 scopes. Scopes below are read verbatim from the provider's published authorization-server and protected-resource metadata.
oauth_evidence: true
overview: 'Minds publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Minds API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Minds
provider_slug: getminds
schemes: []
scope_count: 8
scope_names:
- openid
- email
- profile
- sparks:read
- sparks:write
- sparks:chat
- flows:read
- flows:write
scopes:
- description: OpenID Connect subject/identity.
  flows: []
  scope: openid
- description: Authenticated account email and verification status.
  flows: []
  scope: email
- description: Authenticated account profile claims.
  flows: []
  scope: profile
- description: Read Minds ("sparks") and Audiences.
  flows: []
  scope: sparks:read
- description: Create and modify Minds ("sparks") and Audiences.
  flows: []
  scope: sparks:write
- description: Run chat/completion and research against Minds and Audiences.
  flows: []
  scope: sparks:chat
- description: Read Studies, chats, drafts, runs and research flows.
  flows: []
  scope: flows:read
- description: Create and run Studies, chats, drafts and research flows.
  flows: []
  scope: flows:write
slug: getminds-scopes
source_filename: getminds-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-09-20'\nmethod: searched\nsource: https://getminds.ai/.well-known/oauth-authorization-server\ndocs: https://getminds.ai/mcp/setup\nnote: >-\n  OAuth scopes apply to the Minds MCP server (protected resource\n  https://getminds.ai/mcp). The REST v1 API authenticates with a personal API\n  key and declares no oauth2 scopes. Scopes below are read verbatim from the\n  provider's published authorization-server and protected-resource metadata.\nauthorization_server: https://getminds.ai\nresource: https://getminds.ai/mcp\nscopes:\n- name: openid\n  description: OpenID Connect subject/identity.\n- name: email\n  description: Authenticated account email and verification status.\n- name: profile\n  description: Authenticated account profile claims.\n- name: sparks:read\n  description: Read Minds (\"sparks\") and Audiences.\n- name: sparks:write\n  description: Create and modify Minds (\"sparks\") and Audiences.\n- name: sparks:chat\n  description: Run chat/completion\
  \ and research against Minds and Audiences.\n- name: flows:read\n  description: Read Studies, chats, drafts, runs and research flows.\n- name: flows:write\n  description: Create and run Studies, chats, drafts and research flows.\n"
source_yaml_url: https://artifacts.apis.io/getminds/scopes/getminds-scopes.yml
summary_line: 8 scopes
tags:
- Synthetic Research
- Market Research
- Surveys
- User Research
- Marketing Analytics
- AI Personas
- MCP
- Agent-Native
- GDPR
token_bound: false
token_urls: []
---
