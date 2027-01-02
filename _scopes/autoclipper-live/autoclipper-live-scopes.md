---
api_specs:
- filename: autoclipper-live-clips-api-openapi.yml
  format: yaml
  label: Autoclipper Clips API
  slug: autoclipper-live-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-clips-api-openapi.yml
- filename: autoclipper-live-community-library-api-openapi.yml
  format: yaml
  label: Autoclipper Community Library API
  slug: autoclipper-live-community-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-community-library-api-openapi.yml
- filename: autoclipper-live-cpm-api-openapi.yml
  format: yaml
  label: Autoclipper CPM API
  slug: autoclipper-live-cpm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-cpm-api-openapi.yml
- filename: autoclipper-live-library-api-openapi.yml
  format: yaml
  label: Autoclipper Library API
  slug: autoclipper-live-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-library-api-openapi.yml
- filename: autoclipper-live-link-api-openapi.yml
  format: yaml
  label: Autoclipper Link API
  slug: autoclipper-live-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-link-api-openapi.yml
- filename: autoclipper-live-networking-cortes-api-openapi.yml
  format: yaml
  label: Autoclipper Networking Cortes API
  slug: autoclipper-live-networking-cortes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-networking-cortes-api-openapi.yml
- filename: autoclipper-live-projects-api-openapi.yml
  format: yaml
  label: Autoclipper Projects API
  slug: autoclipper-live-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-projects-api-openapi.yml
- filename: autoclipper-live-short-links-api-openapi.yml
  format: yaml
  label: Autoclipper Short Links API
  slug: autoclipper-live-short-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-short-links-api-openapi.yml
- filename: autoclipper-live-templates-api-openapi.yml
  format: yaml
  label: Autoclipper Templates API
  slug: autoclipper-live-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-templates-api-openapi.yml
- filename: autoclipper-live-usage-api-openapi.yml
  format: yaml
  label: Autoclipper Usage API
  slug: autoclipper-live-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-usage-api-openapi.yml
- filename: autoclipper-live-webhooks-api-openapi.yml
  format: yaml
  label: Autoclipper Webhooks API
  slug: autoclipper-live-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoclipper-live/openapi/autoclipper-live-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://api.autoclipper.live/integrations/clips/docs#permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Autoclipper Scopes
name_suffix: OAuth Scopes
note: The REST OpenAPI declares no oauth2 scheme; these scopes come from the provider-served OAuth protected-resource metadata and the MCP docs. The blog scopes belong to a blog MCP resource advertised at the host-root protected-resource document; it has no public docs (integrations/blog/docs 404).
oauth_evidence: true
overview: 'Autoclipper publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Autoclipper API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Autoclipper
provider_slug: autoclipper-live
schemes: []
scope_count: 8
scope_names:
- clips
- clips:read
- blog:read
- blog:write
- blog:publish
- blog:delete
- blog:settings
- blog:media
scopes:
- description: 'Full access: all 52 tools. Implies clips:read.'
  flows: []
  scope: clips
- description: 'Read only: the 28 Read tools. Tools that create, change or delete are not offered and cannot be called.'
  flows: []
  scope: clips:read
- description: Read blog posts, authors, tags, and context.
  flows: []
  scope: blog:read
- description: Create and update blog posts, authors, and tags.
  flows: []
  scope: blog:write
- description: Publish, unpublish, and schedule blog posts.
  flows: []
  scope: blog:publish
- description: Delete blog posts, authors, tags, and eligible media.
  flows: []
  scope: blog:delete
- description: Read and update blog settings.
  flows: []
  scope: blog:settings
- description: List, upload, assign, and manage blog media.
  flows: []
  scope: blog:media
slug: autoclipper-live-scopes
source_filename: autoclipper-live-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://api.autoclipper.live/.well-known/oauth-protected-resource/integrations/clips/mcp\n- https://api.autoclipper.live/integrations/clips/docs\n- https://api.autoclipper.live/.well-known/oauth-protected-resource\ndocs: https://api.autoclipper.live/integrations/clips/docs#permissions\nscopes:\n- name: clips\n  surface: Clips MCP server\n  description: 'Full access: all 52 tools. Implies clips:read.'\n- name: clips:read\n  surface: Clips MCP server\n  description: 'Read only: the 28 Read tools. Tools that create, change or delete are not offered and cannot be called.'\n- name: blog:read\n  surface: Blog MCP resource (https://api.autoclipper.live/integrations/blog/mcp)\n  description: Read blog posts, authors, tags, and context.\n- name: blog:write\n  surface: Blog MCP resource\n  description: Create and update blog posts, authors, and tags.\n- name: blog:publish\n  surface: Blog MCP resource\n  description: Publish, unpublish,\
  \ and schedule blog posts.\n- name: blog:delete\n  surface: Blog MCP resource\n  description: Delete blog posts, authors, tags, and eligible media.\n- name: blog:settings\n  surface: Blog MCP resource\n  description: Read and update blog settings.\n- name: blog:media\n  surface: Blog MCP resource\n  description: List, upload, assign, and manage blog media.\nnote: The REST OpenAPI declares no oauth2 scheme; these scopes come from the provider-served OAuth protected-resource metadata and the MCP docs. The blog scopes belong to a blog MCP resource advertised\n  at the host-root protected-resource document; it has no public docs (integrations/blog/docs 404).\n"
source_yaml_url: https://artifacts.apis.io/autoclipper-live/scopes/autoclipper-live-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Video
- Artificial Intelligence
- Video Editing
- Short-Form Video
- Content Creation
- Social Media
- MCP
token_bound: false
token_urls: []
---
