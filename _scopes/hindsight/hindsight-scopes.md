---
api_specs:
- filename: hindsight-chat-api-openapi.yml
  format: yaml
  label: Hindsight Chat API
  slug: hindsight-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-chat-api-openapi.yml
- filename: hindsight-deals-api-openapi.yml
  format: yaml
  label: Hindsight Deals API
  slug: hindsight-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-deals-api-openapi.yml
- filename: hindsight-documents-api-openapi.yml
  format: yaml
  label: Hindsight Documents API
  slug: hindsight-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-documents-api-openapi.yml
- filename: hindsight-interviews-api-openapi.yml
  format: yaml
  label: Hindsight Interviews API
  slug: hindsight-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-interviews-api-openapi.yml
- filename: hindsight-tools-api-openapi.yml
  format: yaml
  label: Hindsight Tools API
  slug: hindsight-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hindsight/openapi/hindsight-tools-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.usehindsight.com/integrations/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hindsight Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to workspace API keys (bearer), not declared as OAuth2 scopes in the OpenAPI. Scopes can only reduce access; they never grant beyond the key creator's role or the organization's MCP/API permissions. A key missing a scope receives error code insufficient_scope with required_scopes[].
oauth_evidence: true
overview: 'Hindsight publishes 11 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hindsight API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hindsight
provider_slug: hindsight
schemes: []
scope_count: 11
scope_names:
- deals:read
- documents:read
- competitive_intel:read
- knowledge_base:read
- exports:read
- responses:execute
- documents:write
- knowledge_base:write
- interviews:write
- workflows:read
- workflows:write
scopes:
- description: Read deals
  flows: []
  scope: deals:read
- description: Search and retrieve deal documents
  flows: []
  scope: documents:read
- description: Search competitive assets/intel and use related web research tools
  flows: []
  scope: competitive_intel:read
- description: Search company messaging and knowledge-base documents
  flows: []
  scope: knowledge_base:read
- description: Create, inspect, and download deal exports
  flows: []
  scope: exports:read
- description: Use the Responses API
  flows: []
  scope: responses:execute
- description: Upload documents to deals
  flows: []
  scope: documents:write
- description: Upload knowledge-base documents and competitive intelligence
  flows: []
  scope: knowledge_base:write
- description: Create and update interview requests
  flows: []
  scope: interviews:write
- description: Read workflow metadata
  flows: []
  scope: workflows:read
- description: Create, update, or delete workflows
  flows: []
  scope: workflows:write
slug: hindsight-scopes
source_filename: hindsight-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.usehindsight.com/integrations/api\ndocs: https://docs.usehindsight.com/integrations/api\nnote: Scopes are attached to workspace API keys (bearer), not declared as OAuth2 scopes in the OpenAPI. Scopes can only\n  reduce access; they never grant beyond the key creator's role or the organization's MCP/API permissions. A key missing a\n  scope receives error code insufficient_scope with required_scopes[].\nscopes:\n- {name: 'deals:read', description: Read deals, deal schema, datasets, and comparable-deal data, recommended_default: true}\n- {name: 'documents:read', description: Search and retrieve deal documents, recommended_default: true}\n- {name: 'competitive_intel:read', description: Search competitive assets/intel and use related web research tools, recommended_default: true}\n- {name: 'knowledge_base:read', description: Search company messaging and knowledge-base documents, recommended_default: true}\n- {name:\
  \ 'exports:read', description: 'Create, inspect, and download deal exports'}\n- {name: 'responses:execute', description: Use the Responses API}\n- {name: 'documents:write', description: Upload documents to deals}\n- {name: 'knowledge_base:write', description: Upload knowledge-base documents and competitive intelligence}\n- {name: 'interviews:write', description: Create and update interview requests}\n- {name: 'workflows:read', description: Read workflow metadata}\n- {name: 'workflows:write', description: 'Create, update, or delete workflows'}\n"
source_yaml_url: https://artifacts.apis.io/hindsight/scopes/hindsight-scopes.yml
summary_line: 11 scopes
tags:
- Company
- Sales
- Revenue Intelligence
- Win-Loss Analysis
- Competitive Intelligence
- AI Agents
- MCP
- Go-To-Market
token_bound: false
token_urls: []
---
