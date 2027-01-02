---
api_specs:
- filename: gixo-ai-account-api-openapi.yml
  format: yaml
  label: Gixo Account API
  slug: gixo-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-account-api-openapi.yml
- filename: gixo-ai-arc-api-openapi.yml
  format: yaml
  label: Gixo Arc API
  slug: gixo-ai-arc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-arc-api-openapi.yml
- filename: gixo-ai-business-api-openapi.yml
  format: yaml
  label: Gixo Business API
  slug: gixo-ai-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-business-api-openapi.yml
- filename: gixo-ai-folio-api-openapi.yml
  format: yaml
  label: Gixo Folio API
  slug: gixo-ai-folio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-folio-api-openapi.yml
- filename: gixo-ai-keystoneapi-api-openapi.yml
  format: yaml
  label: Gixo Keystone API
  slug: gixo-ai-keystoneapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-keystoneapi-api-openapi.yml
- filename: gixo-ai-lex-api-openapi.yml
  format: yaml
  label: Gixo Lex API
  slug: gixo-ai-lex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-lex-api-openapi.yml
- filename: gixo-ai-lumen-api-openapi.yml
  format: yaml
  label: Gixo Lumen API
  slug: gixo-ai-lumen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-lumen-api-openapi.yml
- filename: gixo-ai-platformcatalog-api-openapi.yml
  format: yaml
  label: Gixo Platform Catalog API
  slug: gixo-ai-platformcatalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformcatalog-api-openapi.yml
- filename: gixo-ai-platformcommerce-api-openapi.yml
  format: yaml
  label: Gixo Platform Commerce API
  slug: gixo-ai-platformcommerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformcommerce-api-openapi.yml
- filename: gixo-ai-platformcredentials-api-openapi.yml
  format: yaml
  label: Gixo Platform Credentials API
  slug: gixo-ai-platformcredentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformcredentials-api-openapi.yml
- filename: gixo-ai-platformevaluation-api-openapi.yml
  format: yaml
  label: Gixo Platform Evaluation API
  slug: gixo-ai-platformevaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformevaluation-api-openapi.yml
- filename: gixo-ai-platformnative-api-openapi.yml
  format: yaml
  label: Gixo Platform Native API
  slug: gixo-ai-platformnative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformnative-api-openapi.yml
- filename: gixo-ai-platformsandbox-api-openapi.yml
  format: yaml
  label: Gixo Platform Sandbox API
  slug: gixo-ai-platformsandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformsandbox-api-openapi.yml
- filename: gixo-ai-prism-api-openapi.yml
  format: yaml
  label: Gixo Prism API
  slug: gixo-ai-prism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-prism-api-openapi.yml
- filename: gixo-ai-quill-api-openapi.yml
  format: yaml
  label: Gixo Quill API
  slug: gixo-ai-quill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-quill-api-openapi.yml
authorization_urls: []
description: ''
docs: https://gixo.ai/docs/api#keys
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Gixo Scopes
name_suffix: OAuth Scopes
note: 'No scope reaches billing, team management, publishing connections or administration. MCP OAuth authorization server: https://api.descope.com/v1/apps/P2yXWEVRAEwWI9eoFudc9pBAO9S4.'
oauth_evidence: true
overview: 'Gixo publishes 18 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Gixo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Gixo
provider_slug: gixo-ai
schemes: []
scope_count: 18
scope_names:
- quill:read
- quill:write
- lumen:read
- lumen:write
- arc:read
- arc:write
- business:read
- business:write
- lex:read
- lex:write
- prism:read
- prism:write
- mcp
- '{workflow}.read'
- '{workflow}.write'
- openid
- profile
- email
scopes:
- description: GET (status, list, fetch, export) on /api/v1/quill
  flows: []
  scope: quill:read
- description: POST (start work); includes read on /api/v1/quill
  flows: []
  scope: quill:write
- description: GET (status, list, fetch, export) on /api/v1/lumen
  flows: []
  scope: lumen:read
- description: POST (start work); includes read on /api/v1/lumen
  flows: []
  scope: lumen:write
- description: GET (status, list, fetch, export) on /api/v1/arc
  flows: []
  scope: arc:read
- description: POST (start work); includes read on /api/v1/arc
  flows: []
  scope: arc:write
- description: GET (status, list, fetch, export) on /api/v1/business
  flows: []
  scope: business:read
- description: POST (start work); includes read on /api/v1/business
  flows: []
  scope: business:write
- description: GET (status, list, fetch, export) on /api/v1/lex
  flows: []
  scope: lex:read
- description: POST (start work); includes read on /api/v1/lex
  flows: []
  scope: lex:write
- description: GET (status, list, fetch, export) on /api/v1/prism
  flows: []
  scope: prism:read
- description: POST (start work); includes read on /api/v1/prism
  flows: []
  scope: prism:write
- description: The Gixo MCP server at /mcp, where each tool applies its own product's plan
  flows: []
  scope: mcp
- description: Platform key permission to poll and download a workflow's runs
  flows: []
  scope: '{workflow}.read'
- description: Platform key permission for quoting, creating and deleting an output
  flows: []
  scope: '{workflow}.write'
- description: OAuth scope advertised by the MCP protected-resource metadata
  flows: []
  scope: openid
- description: OAuth scope advertised by the MCP protected-resource metadata
  flows: []
  scope: profile
- description: OAuth scope advertised by the MCP protected-resource metadata
  flows: []
  scope: email
slug: gixo-ai-scopes
source_filename: gixo-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://gixo.ai/docs/api\n- https://gixo.ai/platform/native-guide.html\n- https://gixo.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://gixo.ai/docs/api#keys\nscopes:\n- name: quill:read\n  description: GET (status, list, fetch, export) on /api/v1/quill\n  kind: api-key-scope\n- name: quill:write\n  description: POST (start work); includes read on /api/v1/quill\n  kind: api-key-scope\n- name: lumen:read\n  description: GET (status, list, fetch, export) on /api/v1/lumen\n  kind: api-key-scope\n- name: lumen:write\n  description: POST (start work); includes read on /api/v1/lumen\n  kind: api-key-scope\n- name: arc:read\n  description: GET (status, list, fetch, export) on /api/v1/arc\n  kind: api-key-scope\n- name: arc:write\n  description: POST (start work); includes read on /api/v1/arc\n  kind: api-key-scope\n- name: business:read\n  description: GET (status, list, fetch, export) on /api/v1/business\n  kind: api-key-scope\n\
  - name: business:write\n  description: POST (start work); includes read on /api/v1/business\n  kind: api-key-scope\n- name: lex:read\n  description: GET (status, list, fetch, export) on /api/v1/lex\n  kind: api-key-scope\n- name: lex:write\n  description: POST (start work); includes read on /api/v1/lex\n  kind: api-key-scope\n- name: prism:read\n  description: GET (status, list, fetch, export) on /api/v1/prism\n  kind: api-key-scope\n- name: prism:write\n  description: POST (start work); includes read on /api/v1/prism\n  kind: api-key-scope\n- name: mcp\n  description: The Gixo MCP server at /mcp, where each tool applies its own product's plan\n  kind: api-key-scope\n- name: '{workflow}.read'\n  description: Platform key permission to poll and download a workflow's runs\n  kind: platform-permission\n- name: '{workflow}.write'\n  description: Platform key permission for quoting, creating and deleting an output\n  kind: platform-permission\n- name: openid\n  description: OAuth scope advertised\
  \ by the MCP protected-resource metadata\n  kind: oauth\n  source: https://gixo.ai/.well-known/oauth-protected-resource/mcp\n- name: profile\n  description: OAuth scope advertised by the MCP protected-resource metadata\n  kind: oauth\n  source: https://gixo.ai/.well-known/oauth-protected-resource/mcp\n- name: email\n  description: OAuth scope advertised by the MCP protected-resource metadata\n  kind: oauth\n  source: https://gixo.ai/.well-known/oauth-protected-resource/mcp\nnote: 'No scope reaches billing, team management, publishing connections or administration. MCP OAuth authorization server: https://api.descope.com/v1/apps/P2yXWEVRAEwWI9eoFudc9pBAO9S4.'\n"
source_yaml_url: https://artifacts.apis.io/gixo-ai/scopes/gixo-ai-scopes.yml
summary_line: 18 scopes
tags:
- Company
- Artificial Intelligence
- Presentations
- Proposals
- Content Generation
- Legal
- Charts
- MCP
- Project Management
- Documents
token_bound: false
token_urls: []
---
