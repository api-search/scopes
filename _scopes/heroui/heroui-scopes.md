---
api_specs:
- filename: heroui-agents-api-openapi.yml
  format: yaml
  label: HeroUI Agents API
  slug: heroui-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-agents-api-openapi.yml
- filename: heroui-components-api-openapi.yml
  format: yaml
  label: HeroUI Components API
  slug: heroui-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-components-api-openapi.yml
- filename: heroui-connection-api-openapi.yml
  format: yaml
  label: HeroUI Connection API
  slug: heroui-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-connection-api-openapi.yml
- filename: heroui-conversations-api-openapi.yml
  format: yaml
  label: HeroUI Conversations API
  slug: heroui-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-conversations-api-openapi.yml
- filename: heroui-docs-api-openapi.yml
  format: yaml
  label: HeroUI Docs API
  slug: heroui-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-docs-api-openapi.yml
- filename: heroui-integration-api-openapi.yml
  format: yaml
  label: HeroUI Integration API
  slug: heroui-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-integration-api-openapi.yml
- filename: heroui-knowledge-api-openapi.yml
  format: yaml
  label: HeroUI Knowledge API
  slug: heroui-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-knowledge-api-openapi.yml
- filename: heroui-mcp-connections-api-openapi.yml
  format: yaml
  label: HeroUI MCP connections API
  slug: heroui-mcp-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-mcp-connections-api-openapi.yml
- filename: heroui-page-api-openapi.yml
  format: yaml
  label: HeroUI Page API
  slug: heroui-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-page-api-openapi.yml
- filename: heroui-runs-api-openapi.yml
  format: yaml
  label: HeroUI Runs API
  slug: heroui-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-runs-api-openapi.yml
- filename: heroui-search-api-openapi.yml
  format: yaml
  label: HeroUI Search API
  slug: heroui-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-search-api-openapi.yml
- filename: heroui-skills-api-openapi.yml
  format: yaml
  label: HeroUI Skills API
  slug: heroui-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-skills-api-openapi.yml
- filename: heroui-themes-api-openapi.yml
  format: yaml
  label: HeroUI Themes API
  slug: heroui-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-themes-api-openapi.yml
- filename: heroui-users-api-openapi.yml
  format: yaml
  label: HeroUI Users API
  slug: heroui-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-users-api-openapi.yml
- filename: heroui-webhooks-api-openapi.yml
  format: yaml
  label: HeroUI Webhooks API
  slug: heroui-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-webhooks-api-openapi.yml
- filename: heroui-workspaces-api-openapi.yml
  format: yaml
  label: HeroUI Workspaces API
  slug: heroui-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-workspaces-api-openapi.yml
- filename: heroui-health-api-openapi.yml
  format: yaml
  label: HeroUI Health API
  slug: heroui-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heroui/openapi/heroui-health-api-openapi.yml
authorization_urls: []
description: ''
docs: https://heroui.pro/docs/agents/api-reference/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: HeroUI Scopes
name_suffix: OAuth Scopes
note: Permissions are attached to workspace API keys and selected at OAuth consent for the Agents MCP (https://heroui.pro/docs/agents/mcp). The OpenAPI declares http bearer schemes, not an oauth2 securityScheme, so these were read from the docs. A key lacking a permission gets 403 insufficient_scope.
oauth_evidence: true
overview: 'HeroUI publishes 17 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the HeroUI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HeroUI
provider_slug: heroui
schemes: []
scope_count: 17
scope_names:
- auth_tokens:create
- users:read
- conversations:read
- runs:read
- knowledge:read
- knowledge:write
- workspaces:read
- usage:read
- agents:read
- agents:write
- agents:archive
- mcp_servers:read
- mcp_servers:write
- webhooks:read
- webhooks:write
- api_keys:create
- offline_access
scopes:
- description: Connect the Agent to your app — allow people to use this Agent in your app.
  flows: []
  scope: auth_tokens:create
- description: See the people who have used this Agent.
  flows: []
  scope: users:read
- description: See conversations and messages between people and this Agent.
  flows: []
  scope: conversations:read
- description: View this Agent's run history, including status, latency, and tool activity.
  flows: []
  scope: runs:read
- description: List knowledge documents and inspect their extracted markdown.
  flows: []
  scope: knowledge:read
- description: Add, update, refresh, schedule, and delete knowledge documents.
  flows: []
  scope: knowledge:write
- description: List granted workspaces.
  flows: []
  scope: workspaces:read
- description: Read workspace usage, credits, and limits.
  flows: []
  scope: usage:read
- description: List Agents and inspect configuration.
  flows: []
  scope: agents:read
- description: Create Agents and update configuration.
  flows: []
  scope: agents:write
- description: Archive or restore Agents; owner required.
  flows: []
  scope: agents:archive
- description: Inspect third-party MCP connections.
  flows: []
  scope: mcp_servers:read
- description: Manage connections and discover tools; owner required.
  flows: []
  scope: mcp_servers:write
- description: Inspect webhook configuration and deliveries; owner required.
  flows: []
  scope: webhooks:read
- description: Configure webhooks and test or retry delivery; owner required.
  flows: []
  scope: webhooks:write
- description: Create a narrow integration key; owner plus auth_tokens:create required.
  flows: []
  scope: api_keys:create
- description: 'OAuth only: rotating refresh tokens lasting up to 30 days when "Stay connected between sessions" is approved (Agents MCP).'
  flows: []
  scope: offline_access
slug: heroui-scopes
source_filename: heroui-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://heroui.pro/docs/agents/api-reference/authentication\ndocs: https://heroui.pro/docs/agents/api-reference/authentication\nnote: Permissions are attached to workspace API keys and selected at OAuth consent for the Agents MCP (https://heroui.pro/docs/agents/mcp). The OpenAPI declares http bearer schemes, not an oauth2 securityScheme, so these were read from the docs. A key lacking a permission gets 403 insufficient_scope.\nscopes:\n- name: auth_tokens:create\n  description: Connect the Agent to your app — allow people to use this Agent in your app.\n  grant: oauth+api-key\n- name: users:read\n  description: See the people who have used this Agent.\n  grant: oauth+api-key\n- name: conversations:read\n  description: See conversations and messages between people and this Agent.\n  grant: oauth+api-key\n- name: runs:read\n  description: View this Agent's run history, including status, latency, and tool activity.\n  grant: oauth+api-key\n\
  - name: knowledge:read\n  description: List knowledge documents and inspect their extracted markdown.\n  grant: oauth+api-key\n- name: knowledge:write\n  description: Add, update, refresh, schedule, and delete knowledge documents.\n  grant: oauth+api-key\n- name: workspaces:read\n  description: List granted workspaces.\n  grant: oauth+api-key\n- name: usage:read\n  description: Read workspace usage, credits, and limits.\n  grant: oauth+api-key\n- name: agents:read\n  description: List Agents and inspect configuration.\n  grant: oauth+api-key\n- name: agents:write\n  description: Create Agents and update configuration.\n  grant: oauth+api-key\n- name: agents:archive\n  description: Archive or restore Agents; owner required.\n  grant: oauth+api-key\n- name: mcp_servers:read\n  description: Inspect third-party MCP connections.\n  grant: oauth+api-key\n- name: mcp_servers:write\n  description: Manage connections and discover tools; owner required.\n  grant: oauth+api-key\n- name: webhooks:read\n\
  \  description: Inspect webhook configuration and deliveries; owner required.\n  grant: oauth+api-key\n- name: webhooks:write\n  description: Configure webhooks and test or retry delivery; owner required.\n  grant: oauth+api-key\n- name: api_keys:create\n  description: Create a narrow integration key; owner plus auth_tokens:create required.\n  grant: oauth+api-key\n- name: offline_access\n  description: 'OAuth only: rotating refresh tokens lasting up to 30 days when \"Stay connected between sessions\" is approved (Agents MCP).'\n  grant: oauth\n"
source_yaml_url: https://artifacts.apis.io/heroui/scopes/heroui-scopes.yml
summary_line: 17 scopes
tags:
- Company
- UI Components
- React
- React Native
- Tailwind CSS
- Design Systems
- Open Source
- Generative UI
- AI Agents
token_bound: false
token_urls: []
---
