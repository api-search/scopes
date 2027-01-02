---
api_specs:
- filename: vimmerse-agent-api-openapi.yml
  format: yaml
  label: Vimmerse Agent API
  slug: vimmerse-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-agent-api-openapi.yml
- filename: vimmerse-asset-api-openapi.yml
  format: yaml
  label: Vimmerse Asset API
  slug: vimmerse-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-asset-api-openapi.yml
- filename: vimmerse-audio-api-openapi.yml
  format: yaml
  label: Vimmerse Audio API
  slug: vimmerse-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-audio-api-openapi.yml
- filename: vimmerse-event-api-openapi.yml
  format: yaml
  label: Vimmerse Event API
  slug: vimmerse-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-event-api-openapi.yml
- filename: vimmerse-image-api-openapi.yml
  format: yaml
  label: Vimmerse Image API
  slug: vimmerse-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-image-api-openapi.yml
- filename: vimmerse-media-api-openapi.yml
  format: yaml
  label: Vimmerse Media API
  slug: vimmerse-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-media-api-openapi.yml
- filename: vimmerse-other-api-openapi.yml
  format: yaml
  label: Vimmerse Other API
  slug: vimmerse-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-other-api-openapi.yml
- filename: vimmerse-statistics-api-openapi.yml
  format: yaml
  label: Vimmerse Statistics API
  slug: vimmerse-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-statistics-api-openapi.yml
- filename: vimmerse-story-api-openapi.yml
  format: yaml
  label: Vimmerse Story API
  slug: vimmerse-story-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-story-api-openapi.yml
- filename: vimmerse-text-api-openapi.yml
  format: yaml
  label: Vimmerse Text API
  slug: vimmerse-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-text-api-openapi.yml
- filename: vimmerse-video-api-openapi.yml
  format: yaml
  label: Vimmerse Video API
  slug: vimmerse-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-video-api-openapi.yml
- filename: vimmerse-workflow-api-openapi.yml
  format: yaml
  label: Vimmerse Workflow API
  slug: vimmerse-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-workflow-api-openapi.yml
- filename: vimmerse-zeroclick-api-openapi.yml
  format: yaml
  label: Vimmerse Zeroclick API
  slug: vimmerse-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-zeroclick-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Vimmerse Scopes
name_suffix: OAuth Scopes
note: Descriptions are the standard meaning of each scope; the provider publishes the names only.
oauth_evidence: true
overview: 'Vimmerse publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Vimmerse API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Vimmerse
provider_slug: vimmerse
schemes: []
scope_count: 4
scope_names:
- mcp:tools
- openid
- profile
- email
scopes:
- description: Access to the Vimmerse MCP server tools
  flows: []
  scope: mcp:tools
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile
  flows: []
  scope: profile
- description: Account email address
  flows: []
  scope: email
slug: vimmerse-scopes
source_filename: vimmerse-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Vimmerse OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://api.vimmerse.net/.well-known/oauth-protected-resource (scopes_supported, HTTP 200)\napi: Vimmerse MCP Server\nscopes:\n- name: mcp:tools\n  description: Access to the Vimmerse MCP server tools\n- name: openid\n  description: OpenID Connect sign-in\n- name: profile\n  description: Basic profile\n- name: email\n  description: Account email address\nnote: Descriptions are the standard meaning of each scope; the provider publishes the names only.\n"
source_yaml_url: https://artifacts.apis.io/vimmerse/scopes/vimmerse-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Video Generation
- Image Generation
- Generative AI
- Audio
- MCP
- Agentic Commerce
- Media
token_bound: false
token_urls: []
---
