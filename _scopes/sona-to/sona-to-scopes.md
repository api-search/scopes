---
api_specs:
- filename: sona-to-account-api-openapi.yml
  format: yaml
  label: sona.to Account API
  slug: sona-to-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-account-api-openapi.yml
- filename: sona-to-analytics-api-openapi.yml
  format: yaml
  label: sona.to Analytics API
  slug: sona-to-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-analytics-api-openapi.yml
- filename: sona-to-channels-api-openapi.yml
  format: yaml
  label: sona.to Channels API
  slug: sona-to-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-channels-api-openapi.yml
- filename: sona-to-files-api-openapi.yml
  format: yaml
  label: sona.to Files API
  slug: sona-to-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-files-api-openapi.yml
- filename: sona-to-posts-api-openapi.yml
  format: yaml
  label: sona.to Posts API
  slug: sona-to-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-posts-api-openapi.yml
- filename: sona-to-seo-api-openapi.yml
  format: yaml
  label: sona.to SEO API
  slug: sona-to-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-seo-api-openapi.yml
- filename: sona-to-webhooks-api-openapi.yml
  format: yaml
  label: sona.to Webhooks API
  slug: sona-to-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developers.sona.to/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: sona.to Scopes
name_suffix: OAuth Scopes
note: The REST API declares only an http bearer scheme (no oauth2 securityScheme); scopes are attributes of the token, reported by GET /me (scopes.read, scopes.write). The MCP server uses OAuth 2.1 with PKCE and dynamic client registration for the same read/write scopes.
oauth_evidence: true
overview: 'sona.to publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the sona.to API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: sona.to
provider_slug: sona-to
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: Read access. The spec says "Read access is always available." A read-only token exposes the 18 read MCP tools.
  flows: []
  scope: read
- description: Required for write actions (creating, editing or cancelling posts, uploads, SEO projects/audits/fixes, AI Visibility runs). Operations state "Requires the `write` scope." A write token exposes all 34 MCP tools.
  flows: []
  scope: write
slug: sona-to-scopes
source_filename: sona-to-scopes.yml
source_heading: OAuth Scopes
source_url: https://developers.sona.to/openapi.json
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.sona.to/openapi.json\ndocs: https://developers.sona.to/mcp\nsources:\n- https://developers.sona.to/openapi.json\n- https://developers.sona.to/mcp\nscopes:\n- name: read\n  description: Read access. The spec says \"Read access is always available.\" A read-only token exposes the 18 read MCP tools.\n- name: write\n  description: Required for write actions (creating, editing or cancelling posts, uploads, SEO projects/audits/fixes, AI Visibility runs). Operations state \"Requires the `write` scope.\" A write token exposes all 34 MCP tools.\nnote: The REST API declares only an http bearer scheme (no oauth2 securityScheme); scopes are attributes of the token, reported by GET /me (scopes.read, scopes.write). The MCP server uses OAuth 2.1 with PKCE and dynamic client registration for the same read/write scopes.\n"
source_yaml_url: https://artifacts.apis.io/sona-to/scopes/sona-to-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Social Media
- Social Media Management
- Scheduling
- SEO
- Rank Tracking
- AI Visibility
- Analytics
- MCP
- Webhook
token_bound: false
token_urls: []
---
