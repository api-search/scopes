---
api_specs:
- filename: easycontent-io-account-and-projects-api-openapi.yml
  format: yaml
  label: EasyContent Account and projects API
  slug: easycontent-io-account-and-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-account-and-projects-api-openapi.yml
- filename: easycontent-io-briefs-api-openapi.yml
  format: yaml
  label: EasyContent Briefs API
  slug: easycontent-io-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-briefs-api-openapi.yml
- filename: easycontent-io-comments-api-openapi.yml
  format: yaml
  label: EasyContent Comments API
  slug: easycontent-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-comments-api-openapi.yml
- filename: easycontent-io-content-items-api-openapi.yml
  format: yaml
  label: EasyContent Content items API
  slug: easycontent-io-content-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-content-items-api-openapi.yml
- filename: easycontent-io-custom-structure-api-openapi.yml
  format: yaml
  label: EasyContent Custom Structure API
  slug: easycontent-io-custom-structure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-custom-structure-api-openapi.yml
- filename: easycontent-io-fields-and-suggestions-api-openapi.yml
  format: yaml
  label: EasyContent Fields and suggestions API
  slug: easycontent-io-fields-and-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-fields-and-suggestions-api-openapi.yml
- filename: easycontent-io-files-api-openapi.yml
  format: yaml
  label: EasyContent Files API
  slug: easycontent-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-files-api-openapi.yml
- filename: easycontent-io-folders-api-openapi.yml
  format: yaml
  label: EasyContent Folders API
  slug: easycontent-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-folders-api-openapi.yml
- filename: easycontent-io-history-and-activity-api-openapi.yml
  format: yaml
  label: EasyContent History and activity API
  slug: easycontent-io-history-and-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-history-and-activity-api-openapi.yml
- filename: easycontent-io-share-links-api-openapi.yml
  format: yaml
  label: EasyContent Share links API
  slug: easycontent-io-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-share-links-api-openapi.yml
- filename: easycontent-io-tags-and-categories-api-openapi.yml
  format: yaml
  label: EasyContent Tags and categories API
  slug: easycontent-io-tags-and-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-tags-and-categories-api-openapi.yml
- filename: easycontent-io-templates-api-openapi.yml
  format: yaml
  label: EasyContent Templates API
  slug: easycontent-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-templates-api-openapi.yml
- filename: easycontent-io-users-api-openapi.yml
  format: yaml
  label: EasyContent Users API
  slug: easycontent-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-users-api-openapi.yml
- filename: easycontent-io-versions-api-openapi.yml
  format: yaml
  label: EasyContent Versions API
  slug: easycontent-io-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-versions-api-openapi.yml
- filename: easycontent-io-workflow-and-assignments-api-openapi.yml
  format: yaml
  label: EasyContent Workflow and assignments API
  slug: easycontent-io-workflow-and-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-workflow-and-assignments-api-openapi.yml
- filename: easycontent-io-zapier-api-openapi.yml
  format: yaml
  label: EasyContent Zapier API
  slug: easycontent-io-zapier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-zapier-api-openapi.yml
- filename: easycontent-io-styleguides-api-openapi.yml
  format: yaml
  label: EasyContent Styleguides API
  slug: easycontent-io-styleguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/easycontent-io/openapi/easycontent-io-styleguides-api-openapi.yml
authorization_urls: []
description: ''
docs: https://easycontent.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: EasyContent Scopes
name_suffix: OAuth Scopes
note: The REST API v3 uses Bearer API keys, not OAuth scopes; OAuth applies to the MCP server.
oauth_evidence: true
overview: 'EasyContent publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the EasyContent API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EasyContent
provider_slug: easycontent-io
schemes: []
scope_count: 1
scope_names:
- easycontent
scopes:
- description: Single scope advertised in the MCP protected resource metadata (scopes_supported) and in the WWW-Authenticate challenge; it grants the account access the signed-in user has.
  flows: []
  scope: easycontent
slug: easycontent-io-scopes
source_filename: easycontent-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://mcp.easycontent.io/.well-known/oauth-protected-resource/mcp\ndocs: https://easycontent.io/mcp\nscopes:\n- name: easycontent\n  description: Single scope advertised in the MCP protected resource metadata (scopes_supported) and in the WWW-Authenticate challenge; it grants the account access\n    the signed-in user has.\n  surface: MCP server\n  evidence: https://mcp.easycontent.io/.well-known/oauth-protected-resource/mcp (200)\nauthorization_servers:\n- https://easycontent.io\nnote: The REST API v3 uses Bearer API keys, not OAuth scopes; OAuth applies to the MCP server.\n"
source_yaml_url: https://artifacts.apis.io/easycontent-io/scopes/easycontent-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Content Management
- Content Workflow
- Approvals
- Collaboration
- Marketing
- MCP
- Webhook
token_bound: false
token_urls: []
---
