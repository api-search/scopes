---
api_specs:
- filename: autorfp-ai-discovery-api-openapi.yml
  format: yaml
  label: AutoRFP.ai Discovery API
  slug: autorfp-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorfp-ai/openapi/autorfp-ai-discovery-api-openapi.yml
- filename: autorfp-ai-mcp-api-openapi.yml
  format: yaml
  label: AutoRFP.ai MCP API
  slug: autorfp-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorfp-ai/openapi/autorfp-ai-mcp-api-openapi.yml
authorization_urls:
- https://api.autorfp.ai/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: AutoRFP.ai Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AutoRFP.ai publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the AutoRFP.ai API on a user''s behalf.


  Tokens are issued from https://api.autorfp.ai/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AutoRFP.ai
provider_slug: autorfp-ai
schemes:
- description: Authorization Code with PKCE. Access remains limited by the authorized user permissions.
  flows:
  - authorizationUrl: https://api.autorfp.ai/authorize
    flow: authorizationCode
    tokenUrl: https://api.autorfp.ai/token
  name: oauth2
  source: openapi/autorfp-ai-openapi.json
scope_count: 6
scope_names:
- content
- content:read
- projects
- projects:read
- tags
- tags:read
scopes:
- description: Search and read approved content, and add or update content.
  flows:
  - authorizationCode
  scope: content
- description: Search and read approved content and its usage.
  flows:
  - authorizationCode
  scope: content:read
- description: Read projects and their requirements, and write to them.
  flows:
  - authorizationCode
  scope: projects
- description: Read projects and their requirements.
  flows:
  - authorizationCode
  scope: projects:read
- description: Read and update the workspace tag vocabulary.
  flows:
  - authorizationCode
  scope: tags
- description: Read the workspace tag vocabulary.
  flows:
  - authorizationCode
  scope: tags:read
slug: autorfp-ai-scopes
source_filename: autorfp-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/autorfp-ai-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/autorfp-ai-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.autorfp.ai/authorize\n    tokenUrl: https://api.autorfp.ai/token\n  description: Authorization Code with PKCE. Access remains limited by the authorized user permissions.\nscopes:\n- scope: content\n  description: Search and read approved content, and add or update content.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/autorfp-ai-openapi.json\n- scope: content:read\n  description: Search and read approved content and its usage.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/autorfp-ai-openapi.json\n- scope: projects\n  description: Read projects and their requirements, and write to them.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/autorfp-ai-openapi.json\n- scope: projects:read\n  description: Read projects and their\
  \ requirements.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/autorfp-ai-openapi.json\n- scope: tags\n  description: Read and update the workspace tag vocabulary.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/autorfp-ai-openapi.json\n- scope: tags:read\n  description: Read the workspace tag vocabulary.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/autorfp-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/autorfp-ai/scopes/autorfp-ai-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Company
- Artificial Intelligence
- RFP
- Automation
- Software-as-a-Service
- Fintech
token_bound: false
token_urls:
- https://api.autorfp.ai/token
---
