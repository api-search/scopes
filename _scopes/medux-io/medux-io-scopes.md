---
api_specs:
- filename: medux-io-ai-avatar-api-openapi.yml
  format: yaml
  label: Medux AI Avatar API
  slug: medux-io-ai-avatar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-ai-avatar-api-openapi.yml
- filename: medux-io-developer-tools-api-openapi.yml
  format: yaml
  label: Medux Developer Tools API
  slug: medux-io-developer-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-developer-tools-api-openapi.yml
- filename: medux-io-documents-pdf-api-openapi.yml
  format: yaml
  label: Medux Documents & PDF API
  slug: medux-io-documents-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-documents-pdf-api-openapi.yml
- filename: medux-io-image-api-openapi.yml
  format: yaml
  label: Medux Image API
  slug: medux-io-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-image-api-openapi.yml
- filename: medux-io-video-api-openapi.yml
  format: yaml
  label: Medux Video API
  slug: medux-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-video-api-openapi.yml
- filename: medux-io-voice-audio-api-openapi.yml
  format: yaml
  label: Medux Voice & Audio API
  slug: medux-io-voice-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-voice-audio-api-openapi.yml
authorization_urls: []
description: ''
docs: https://github.com/MeduxIO/medux-mcp-examples/blob/main/docs/connection.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Medux Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Medux publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Medux API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Medux
provider_slug: medux-io
schemes: []
scope_count: 1
scope_names:
- mcp:tools
scopes:
- description: Call Medux MCP tools. OAuth tokens only grant mcp:tools and cannot call account-management APIs.
  flows: []
  scope: mcp:tools
slug: medux-io-scopes
source_filename: medux-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://medux.io/.well-known/oauth-authorization-server\ndocs: https://github.com/MeduxIO/medux-mcp-examples/blob/main/docs/connection.md\napplies_to: Medux MCP server (https://medux.io/mcp); the REST API authenticates only with an API key\nscopes:\n- name: mcp:tools\n  description: Call Medux MCP tools. OAuth tokens only grant mcp:tools and cannot call account-management APIs.\n"
source_yaml_url: https://artifacts.apis.io/medux-io/scopes/medux-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Video
- Image Generation
- Text-to-Speech
- Voice Cloning
- Avatars
- Media Processing
- Document Conversion
- MCP
- Generative AI
token_bound: false
token_urls: []
---
