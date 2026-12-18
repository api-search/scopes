---
api_specs:
- filename: grep-ai-agent-to-agent-api-openapi.yml
  format: yaml
  label: Grep AI Agent To Agent API
  slug: grep-ai-agent-to-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agent-to-agent-api-openapi.yml
- filename: grep-ai-agentrun-observations-api-openapi.yml
  format: yaml
  label: Grep AI AgentRun observations API
  slug: grep-ai-agentrun-observations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agentrun-observations-api-openapi.yml
- filename: grep-ai-agentrun-onboarding-api-openapi.yml
  format: yaml
  label: Grep AI AgentRun onboarding API
  slug: grep-ai-agentrun-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agentrun-onboarding-api-openapi.yml
- filename: grep-ai-agents-api-openapi.yml
  format: yaml
  label: Grep AI Agents API
  slug: grep-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-agents-api-openapi.yml
- filename: grep-ai-api-keys-api-openapi.yml
  format: yaml
  label: Grep AI API Keys API
  slug: grep-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-api-keys-api-openapi.yml
- filename: grep-ai-attachments-api-openapi.yml
  format: yaml
  label: Grep AI Attachments API
  slug: grep-ai-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-attachments-api-openapi.yml
- filename: grep-ai-batch-schedules-api-openapi.yml
  format: yaml
  label: Grep AI Batch schedules API
  slug: grep-ai-batch-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-batch-schedules-api-openapi.yml
- filename: grep-ai-batches-api-openapi.yml
  format: yaml
  label: Grep AI Batches API
  slug: grep-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-batches-api-openapi.yml
- filename: grep-ai-billing-api-openapi.yml
  format: yaml
  label: Grep AI Billing API
  slug: grep-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-billing-api-openapi.yml
- filename: grep-ai-campaigns-api-openapi.yml
  format: yaml
  label: Grep AI Campaigns API
  slug: grep-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-campaigns-api-openapi.yml
- filename: grep-ai-runs-api-openapi.yml
  format: yaml
  label: Grep AI Runs API
  slug: grep-ai-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grep-ai/openapi/grep-ai-runs-api-openapi.yml
authorization_urls:
- https://api.descope.com/oauth2/v1/apps/authorize
description: ''
docs: https://grep.ai/developers/api/auth
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: Grep AI Scopes
name_suffix: OAuth Scopes
note: The docs auth page tables three scopes (research:read, research:write, billing:read); the OpenAPI also declares experts:read, experts:write and references webhooks:write (no description in the contract). Protected-resource metadata is documented at https://api.grep.ai/.well-known/oauth-protected-resource/api/v2 (not called).
oauth_evidence: true
overview: 'Grep AI publishes 6 OAuth 2.0 scopes via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Grep AI API on a user''s behalf.


  Tokens are issued from https://api.descope.com/oauth2/v1/apps/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Grep AI
provider_slug: grep-ai
schemes:
- description: Use a Descope-issued OAuth access token minted for the Grep Public API v2 resource.
  flows:
  - authorizationUrl: https://api.descope.com/oauth2/v1/apps/authorize
    flow: authorizationCode
    tokenUrl: https://api.descope.com/oauth2/v1/apps/token
  - flow: clientCredentials
    tokenUrl: https://api.descope.com/oauth2/v1/apps/token
  name: GrepOAuth2
  source: openapi/grep-ai-openapi.yml
scope_count: 6
scope_names:
- billing:read
- experts:read
- experts:write
- research:read
- research:write
- webhooks:write
scopes:
- description: Read billing and usage information.
  flows:
  - authorizationCode
  - clientCredentials
  scope: billing:read
- description: Read custom experts, their configuration, context files, versions, skills, and tool catalogs.
  flows:
  - authorizationCode
  - clientCredentials
  scope: experts:read
- description: Create, build, update, share, and manage custom experts, their context files, and custom skills.
  flows:
  - authorizationCode
  - clientCredentials
  scope: experts:write
- description: Read research jobs, reports, files, timelines, quota, and usage.
  flows:
  - authorizationCode
  - clientCredentials
  scope: research:read
- description: Start runs and manage attachments.
  flows:
  - authorizationCode
  - clientCredentials
  scope: research:write
- description: ''
  flows: []
  scope: webhooks:write
slug: grep-ai-scopes
source_filename: grep-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://grep.ai/developers/api/auth\nschemes:\n- name: GrepOAuth2\n  source: openapi/grep-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.descope.com/oauth2/v1/apps/authorize\n    tokenUrl: https://api.descope.com/oauth2/v1/apps/token\n  - flow: clientCredentials\n    tokenUrl: https://api.descope.com/oauth2/v1/apps/token\n  description: Use a Descope-issued OAuth access token minted for the Grep Public API v2 resource.\nscopes:\n- scope: billing:read\n  description: Read billing and usage information.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/grep-ai-openapi.yml\n  - https://grep.ai/developers/api/auth\n  docs_description: Reserved for stricter billing reads as the billing surface grows.\n- scope: experts:read\n  description: Read custom experts, their configuration, context files, versions, skills, and tool catalogs.\n  flows:\n  - authorizationCode\n\
  \  - clientCredentials\n  sources:\n  - openapi/grep-ai-openapi.yml\n- scope: experts:write\n  description: Create, build, update, share, and manage custom experts, their context files, and custom\n    skills.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/grep-ai-openapi.yml\n- scope: research:read\n  description: Read research jobs, reports, files, timelines, quota, and usage.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/grep-ai-openapi.yml\n  - https://grep.ai/developers/api/auth\n  docs_description: Read research jobs, reports, files, timelines, quota, and usage.\n- scope: research:write\n  description: Start runs and manage attachments.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/grep-ai-openapi.yml\n  - https://grep.ai/developers/api/auth\n  docs_description: Start research and manage research attachments.\n- scope: webhooks:write\n  sources:\n  - openapi/grep-ai-openapi.yml\n\
  docs: https://grep.ai/developers/api/auth\nnote: The docs auth page tables three scopes (research:read, research:write, billing:read); the OpenAPI\n  also declares experts:read, experts:write and references webhooks:write (no description in the contract).\n  Protected-resource metadata is documented at https://api.grep.ai/.well-known/oauth-protected-resource/api/v2\n  (not called).\n"
source_yaml_url: https://artifacts.apis.io/grep-ai/scopes/grep-ai-scopes.yml
summary_line: 6 scopes · authorizationCode/clientCredentials
tags:
- Company
- Artificial Intelligence
- AI Agents
- Automation
- Compliance
- Due Diligence
- MCP
- Y Combinator
token_bound: false
token_urls:
- https://api.descope.com/oauth2/v1/apps/token
---
