---
api_specs:
- filename: sim-access-grants-api-openapi.yml
  format: yaml
  label: Sim Access Grants API
  slug: sim-access-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-access-grants-api-openapi.yml
- filename: sim-access-requests-api-openapi.yml
  format: yaml
  label: Sim Access Requests API
  slug: sim-access-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-access-requests-api-openapi.yml
- filename: sim-audit-logs-api-openapi.yml
  format: yaml
  label: Sim Audit Logs API
  slug: sim-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-audit-logs-api-openapi.yml
- filename: sim-billing-api-openapi.yml
  format: yaml
  label: Sim Billing API
  slug: sim-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-billing-api-openapi.yml
- filename: sim-catalog-api-openapi.yml
  format: yaml
  label: Sim Catalog API
  slug: sim-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-catalog-api-openapi.yml
- filename: sim-credentials-api-openapi.yml
  format: yaml
  label: Sim Credentials API
  slug: sim-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-credentials-api-openapi.yml
- filename: sim-custom-tools-api-openapi.yml
  format: yaml
  label: Sim Custom Tools API
  slug: sim-custom-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-custom-tools-api-openapi.yml
- filename: sim-files-api-openapi.yml
  format: yaml
  label: Sim Files API
  slug: sim-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-files-api-openapi.yml
- filename: sim-knowledge-bases-api-openapi.yml
  format: yaml
  label: Sim Knowledge Bases API
  slug: sim-knowledge-bases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-knowledge-bases-api-openapi.yml
- filename: sim-logs-api-openapi.yml
  format: yaml
  label: Sim Logs API
  slug: sim-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-logs-api-openapi.yml
- filename: sim-mcp-servers-api-openapi.yml
  format: yaml
  label: Sim MCP Servers API
  slug: sim-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-mcp-servers-api-openapi.yml
- filename: sim-meta-api-openapi.yml
  format: yaml
  label: Sim Meta API
  slug: sim-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-meta-api-openapi.yml
- filename: sim-organizations-api-openapi.yml
  format: yaml
  label: Sim Organizations API
  slug: sim-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-organizations-api-openapi.yml
- filename: sim-permission-groups-api-openapi.yml
  format: yaml
  label: Sim Permission Groups API
  slug: sim-permission-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-permission-groups-api-openapi.yml
- filename: sim-sandboxes-api-openapi.yml
  format: yaml
  label: Sim Sandboxes API
  slug: sim-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-sandboxes-api-openapi.yml
- filename: sim-secrets-api-openapi.yml
  format: yaml
  label: Sim Secrets API
  slug: sim-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-secrets-api-openapi.yml
- filename: sim-skills-api-openapi.yml
  format: yaml
  label: Sim Skills API
  slug: sim-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-skills-api-openapi.yml
- filename: sim-tables-api-openapi.yml
  format: yaml
  label: Sim Tables API
  slug: sim-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-tables-api-openapi.yml
- filename: sim-workflow-runs-api-openapi.yml
  format: yaml
  label: Sim Workflow Runs API
  slug: sim-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workflow-runs-api-openapi.yml
- filename: sim-workflows-api-openapi.yml
  format: yaml
  label: Sim Workflows API
  slug: sim-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workflows-api-openapi.yml
- filename: sim-workspace-sync-api-openapi.yml
  format: yaml
  label: Sim Workspace Sync API
  slug: sim-workspace-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workspace-sync-api-openapi.yml
- filename: sim-workspaces-api-openapi.yml
  format: yaml
  label: Sim Workspaces API
  slug: sim-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sim/openapi/sim-workspaces-api-openapi.yml
authorization_urls:
- https://www.sim.ai/api/auth/oauth2/authorize
description: ''
docs: https://docs.sim.ai/api-reference/authentication
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Sim Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Sim publishes 9 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sim API on a user''s behalf.


  Tokens are issued from https://www.sim.ai/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sim
provider_slug: sim
schemes:
- description: 'Send a Sim OAuth access token in `Authorization: Bearer`. See [OAuth authentication and scopes](https://docs.sim.ai/api-reference/authentication#oauth-access-tokens).'
  flows:
  - authorizationUrl: https://www.sim.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://www.sim.ai/api/auth/oauth2/token
  name: oauthBearer
  source: openapi/sim-openapi.yml
scope_count: 9
scope_names:
- api:read
- api:write
- offline_access
- search:read
- assistant:use
- usage:read
- usage-limits:write
- access-requests:review
- webhooks:manage
scopes:
- description: Read your workspaces, workflows, files, tables, and logs
  flows:
  - authorizationCode
  scope: api:read
- description: Read, create, change, run, and delete resources in your workspaces
  flows:
  - authorizationCode
  scope: api:write
- description: Stay signed in without asking again
  flows:
  - authorizationCode
  scope: offline_access
- description: The Search API and the search tools of Search MCP (personal key scope; also advertised in the authorization server scopes_supported)
  flows: []
  scope: search:read
- description: The Assistant endpoint, and the chat and list_my_chat_history tools of Search MCP
  flows: []
  scope: assistant:use
- description: 'Organization key: read usage summary, breakdown, events and usage limits'
  flows: []
  scope: usage:read
- description: 'Organization key: set default, member and workspace credit limits'
  flows: []
  scope: usage-limits:write
- description: 'Organization key: list, preview and resolve access requests'
  flows: []
  scope: access-requests:review
- description: 'Organization key: manage organization webhook endpoints'
  flows: []
  scope: webhooks:manage
slug: sim-scopes
source_filename: sim-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- openapi/sim-openapi.yml\n- https://docs.sim.ai/api-reference/authentication\n- https://www.sim.ai/.well-known/oauth-authorization-server\nschemes:\n- name: oauthBearer\n  source: openapi/sim-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.sim.ai/api/auth/oauth2/authorize\n    tokenUrl: https://www.sim.ai/api/auth/oauth2/token\n  description: 'Send a Sim OAuth access token in `Authorization: Bearer`. See [OAuth authentication and scopes](https://docs.sim.ai/api-reference/authentication#oauth-access-tokens).'\nscopes:\n- scope: api:read\n  description: Read your workspaces, workflows, files, tables, and logs\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sim-openapi.yml\n- scope: api:write\n  description: Read, create, change, run, and delete resources in your workspaces\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sim-openapi.yml\n- scope: offline_access\n  description:\
  \ Stay signed in without asking again\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sim-openapi.yml\n- scope: search:read\n  description: The Search API and the search tools of Search MCP (personal key scope; also advertised in the authorization server scopes_supported)\n  applies_to: personal-key\n  sources:\n  - https://docs.sim.ai/api-reference/authentication\n- scope: assistant:use\n  description: The Assistant endpoint, and the chat and list_my_chat_history tools of Search MCP\n  applies_to: personal-key\n  sources:\n  - https://docs.sim.ai/api-reference/authentication\n- scope: usage:read\n  description: 'Organization key: read usage summary, breakdown, events and usage limits'\n  applies_to: organization-key\n  sources:\n  - https://docs.sim.ai/api-reference/authentication\n- scope: usage-limits:write\n  description: 'Organization key: set default, member and workspace credit limits'\n  applies_to: organization-key\n  sources:\n  - https://docs.sim.ai/api-reference/authentication\n\
  - scope: access-requests:review\n  description: 'Organization key: list, preview and resolve access requests'\n  applies_to: organization-key\n  sources:\n  - https://docs.sim.ai/api-reference/authentication\n- scope: webhooks:manage\n  description: 'Organization key: manage organization webhook endpoints'\n  applies_to: organization-key\n  sources:\n  - https://docs.sim.ai/api-reference/authentication\ndocs: https://docs.sim.ai/api-reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/sim/scopes/sim-scopes.yml
summary_line: 9 scopes · authorizationCode
tags:
- Company
- AI Agents
- Workflow Automation
- Open Source
- MCP
- LLM
- Integration
- Knowledge Base
- Low-Code
token_bound: false
token_urls:
- https://www.sim.ai/api/auth/oauth2/token
---
