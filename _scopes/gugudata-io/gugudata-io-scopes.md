---
api_specs:
- filename: gugudata-io-ai-api-openapi.yml
  format: yaml
  label: GuGuData AI API
  slug: gugudata-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-ai-api-openapi.yml
- filename: gugudata-io-document-api-openapi.yml
  format: yaml
  label: GuGuData Document API
  slug: gugudata-io-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-document-api-openapi.yml
- filename: gugudata-io-education-api-openapi.yml
  format: yaml
  label: GuGuData Education API
  slug: gugudata-io-education-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-education-api-openapi.yml
- filename: gugudata-io-finance-api-openapi.yml
  format: yaml
  label: GuGuData Finance API
  slug: gugudata-io-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-finance-api-openapi.yml
- filename: gugudata-io-imagerecognition-api-openapi.yml
  format: yaml
  label: GuGuData Imagerecognition API
  slug: gugudata-io-imagerecognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-imagerecognition-api-openapi.yml
- filename: gugudata-io-location-api-openapi.yml
  format: yaml
  label: GuGuData Location API
  slug: gugudata-io-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-location-api-openapi.yml
- filename: gugudata-io-qrcode-barcode-api-openapi.yml
  format: yaml
  label: GuGuData Qrcode Barcode API
  slug: gugudata-io-qrcode-barcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-qrcode-barcode-api-openapi.yml
- filename: gugudata-io-text-api-openapi.yml
  format: yaml
  label: GuGuData Text API
  slug: gugudata-io-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-text-api-openapi.yml
- filename: gugudata-io-websitetools-api-openapi.yml
  format: yaml
  label: GuGuData Websitetools API
  slug: gugudata-io-websitetools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-websitetools-api-openapi.yml
authorization_urls: []
description: ''
docs: https://gugudata.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: GuGuData Scopes
name_suffix: OAuth Scopes
note: The REST API uses appkey authentication and declares no OAuth scopes; OAuth applies only to the Remote MCP server.
oauth_evidence: true
overview: 'GuGuData publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the GuGuData API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GuGuData
provider_slug: gugudata-io
schemes: []
scope_count: 1
scope_names:
- mcp:access
scopes:
- description: Access to the GuGuData Remote MCP resource; the tools exposed are those available to the authorized account (per https://gugudata.io/mcp/).
  flows: []
  scope: mcp:access
slug: gugudata-io-scopes
source_filename: gugudata-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://mcp.gugudata.io/.well-known/oauth-authorization-server\n- https://mcp.gugudata.io/.well-known/oauth-protected-resource/mcp\n- https://gugudata.io/.well-known/oauth-protected-resource\ndocs: https://gugudata.io/mcp/\nsurface: Remote MCP (https://mcp.gugudata.io/mcp)\nscopes:\n- name: mcp:access\n  description: Access to the GuGuData Remote MCP resource; the tools exposed are those available to the authorized account (per https://gugudata.io/mcp/).\n  source: scopes_supported in the authorization-server and protected-resource metadata\nnote: The REST API uses appkey authentication and declares no OAuth scopes; OAuth applies only to the Remote MCP server.\n"
source_yaml_url: https://artifacts.apis.io/gugudata-io/scopes/gugudata-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Data
- Documents
- OCR
- Web Scraping
- Financial Data
- Compliance
- MCP
- Education
token_bound: false
token_urls: []
---
