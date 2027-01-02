---
api_specs:
- filename: unsiloed-ai-authentication-api-openapi.yml
  format: yaml
  label: Unsiloed AI Authentication API
  slug: unsiloed-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-authentication-api-openapi.yml
- filename: unsiloed-ai-batch-api-openapi.yml
  format: yaml
  label: Unsiloed AI Batch API
  slug: unsiloed-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-batch-api-openapi.yml
- filename: unsiloed-ai-classify-api-openapi.yml
  format: yaml
  label: Unsiloed AI Classify API
  slug: unsiloed-ai-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-classify-api-openapi.yml
- filename: unsiloed-ai-extract-api-openapi.yml
  format: yaml
  label: Unsiloed AI Extract API
  slug: unsiloed-ai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-extract-api-openapi.yml
- filename: unsiloed-ai-health-api-openapi.yml
  format: yaml
  label: Unsiloed AI Health API
  slug: unsiloed-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-health-api-openapi.yml
- filename: unsiloed-ai-jobs-api-openapi.yml
  format: yaml
  label: Unsiloed AI Jobs API
  slug: unsiloed-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-jobs-api-openapi.yml
- filename: unsiloed-ai-org-api-openapi.yml
  format: yaml
  label: Unsiloed AI Org API
  slug: unsiloed-ai-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-org-api-openapi.yml
- filename: unsiloed-ai-parse-api-openapi.yml
  format: yaml
  label: Unsiloed AI Parse API
  slug: unsiloed-ai-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-parse-api-openapi.yml
- filename: unsiloed-ai-parse-v2-presigned-upload-api-openapi.yml
  format: yaml
  label: Unsiloed AI Parse v2 (Presigned Upload) API
  slug: unsiloed-ai-parse-v2-presigned-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-parse-v2-presigned-upload-api-openapi.yml
- filename: unsiloed-ai-parse-vision-api-compatible-api-openapi.yml
  format: yaml
  label: Unsiloed AI Parse (Vision-API Compatible) API
  slug: unsiloed-ai-parse-vision-api-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-parse-vision-api-compatible-api-openapi.yml
- filename: unsiloed-ai-pdf-editor-api-openapi.yml
  format: yaml
  label: Unsiloed AI Pdf Editor API
  slug: unsiloed-ai-pdf-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-pdf-editor-api-openapi.yml
- filename: unsiloed-ai-splitter-api-openapi.yml
  format: yaml
  label: Unsiloed AI Splitter API
  slug: unsiloed-ai-splitter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-splitter-api-openapi.yml
- filename: unsiloed-ai-suggest-schema-api-openapi.yml
  format: yaml
  label: Unsiloed AI Suggest Schema API
  slug: unsiloed-ai-suggest-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-suggest-schema-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.unsiloed.ai/docs/integrations/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Unsiloed AI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Unsiloed AI publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Unsiloed AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Unsiloed AI
provider_slug: unsiloed-ai
schemes: []
scope_count: 4
scope_names:
- parse
- classify
- extract
- offline_access
scopes:
- description: parse_document + get_parse_status
  flows: []
  scope: parse
- description: classify_document + get_classify_status
  flows: []
  scope: classify
- description: extract_data + get_extract_status
  flows: []
  scope: extract
- description: Staying signed in. Without it you'll re-authenticate every 15 minutes
  flows: []
  scope: offline_access
slug: unsiloed-ai-scopes
source_filename: unsiloed-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.unsiloed.ai/docs/integrations/mcp-server.md\ndocs: https://www.unsiloed.ai/docs/integrations/mcp-server\napplies_to: MCP server https://mcp.unsiloed.ai/mcp (the REST API uses API keys, not OAuth)\nauthorization_server: https://hydra.unsiloed.ai\nscopes:\n- name: parse\n  description: parse_document + get_parse_status\n- name: classify\n  description: classify_document + get_classify_status\n- name: extract\n  description: extract_data + get_extract_status\n- name: offline_access\n  description: Staying signed in. Without it you'll re-authenticate every 15 minutes\nevidence: https://mcp.unsiloed.ai/.well-known/oauth-protected-resource lists scopes_supported [parse, classify, extract, offline_access] (HTTP 200, 2026-12-24)\n"
source_yaml_url: https://artifacts.apis.io/unsiloed-ai/scopes/unsiloed-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Document Processing
- Document AI
- OCR
- PDF Parsing
- Data Extraction
- Artificial Intelligence
- RAG
- MCP
token_bound: false
token_urls: []
---
