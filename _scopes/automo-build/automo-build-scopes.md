---
api_specs:
- filename: automo-build-agent-api-openapi.yml
  format: yaml
  label: Automo Agent API
  slug: automo-build-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-agent-api-openapi.yml
- filename: automo-build-mcp-api-openapi.yml
  format: yaml
  label: Automo MCP API
  slug: automo-build-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-mcp-api-openapi.yml
- filename: automo-build-oauth-api-openapi.yml
  format: yaml
  label: Automo OAuth API
  slug: automo-build-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-oauth-api-openapi.yml
- filename: automo-build-openapi-json-api-openapi.yml
  format: yaml
  label: Automo Openapi.json API
  slug: automo-build-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-openapi-json-api-openapi.yml
- filename: automo-build-well-known-api-openapi.yml
  format: yaml
  label: Automo .well Known API
  slug: automo-build-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-well-known-api-openapi.yml
- filename: automo-build-agent-access-pilot-api-openapi.yml
  format: yaml
  label: Automo Agent Access pilot API
  slug: automo-build-agent-access-pilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-agent-access-pilot-api-openapi.yml
- filename: automo-build-agent-health-free-api-openapi.yml
  format: yaml
  label: Automo Agent health (free) API
  slug: automo-build-agent-health-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-agent-health-free-api-openapi.yml
- filename: automo-build-health-api-openapi.yml
  format: yaml
  label: Automo Health API
  slug: automo-build-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-health-api-openapi.yml
- filename: automo-build-ip-api-openapi.yml
  format: yaml
  label: Automo Ip API
  slug: automo-build-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-ip-api-openapi.yml
- filename: automo-build-keys-api-openapi.yml
  format: yaml
  label: Automo Keys API
  slug: automo-build-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-keys-api-openapi.yml
- filename: automo-build-probe-me-api-openapi.yml
  format: yaml
  label: Automo Probe Me API
  slug: automo-build-probe-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-probe-me-api-openapi.yml
- filename: automo-build-trace-api-openapi.yml
  format: yaml
  label: Automo Trace API
  slug: automo-build-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-trace-api-openapi.yml
- filename: automo-build-usage-api-openapi.yml
  format: yaml
  label: Automo Usage API
  slug: automo-build-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-usage-api-openapi.yml
- filename: automo-build-utils-api-openapi.yml
  format: yaml
  label: Automo Utils API
  slug: automo-build-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/automo-build/openapi/automo-build-utils-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Automo Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Automo publishes 15 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Automo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Automo
provider_slug: automo-build
schemes: []
scope_count: 15
scope_names:
- workspaces:read
- projects:read
- projects:write
- prompts:write
- sessions:read
- sessions:write
- reviews:read
- reviews:write
- playbooks:read
- playbooks:run
- playbooks:write
- deployments:read
- deployments:write
- chat:read
- billing:write
scopes:
- description: ''
  flows: []
  scope: workspaces:read
- description: ''
  flows: []
  scope: projects:read
- description: ''
  flows: []
  scope: projects:write
- description: ''
  flows: []
  scope: prompts:write
- description: ''
  flows: []
  scope: sessions:read
- description: ''
  flows: []
  scope: sessions:write
- description: ''
  flows: []
  scope: reviews:read
- description: ''
  flows: []
  scope: reviews:write
- description: ''
  flows: []
  scope: playbooks:read
- description: ''
  flows: []
  scope: playbooks:run
- description: ''
  flows: []
  scope: playbooks:write
- description: ''
  flows: []
  scope: deployments:read
- description: ''
  flows: []
  scope: deployments:write
- description: ''
  flows: []
  scope: chat:read
- description: ''
  flows: []
  scope: billing:write
slug: automo-build-scopes
source_filename: automo-build-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-02'\nmethod: searched\nsource: https://automo.build/auth.md\nscopes:\n  - workspaces:read\n  - projects:read\n  - projects:write\n  - prompts:write\n  - sessions:read\n  - sessions:write\n  - reviews:read\n  - reviews:write\n  - playbooks:read\n  - playbooks:run\n  - playbooks:write\n  - deployments:read\n  - deployments:write\n  - chat:read\n  - billing:write\n"
source_yaml_url: https://artifacts.apis.io/automo-build/scopes/automo-build-scopes.yml
summary_line: 15 scopes
tags:
- Artificial Intelligence
- Platform
- Low-Code
- Automation
- Software Development
token_bound: false
token_urls: []
---
