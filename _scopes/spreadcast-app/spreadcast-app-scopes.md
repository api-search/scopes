---
authorization_urls: []
description: Scopes for the Spreadcast remote MCP server (https://spreadcast.app/api/mcp). The two product-facing permission choices on the consent screen -- "Make Drafts" and "Make and Publish" -- map to these OAuth scopes, published in the provider's own Authorization Server Metadata and Protected Resource documents on 2026-12-24.
docs: https://spreadcast.app/docs/connect-ai-assistant
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Spreadcast Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Spreadcast publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Spreadcast API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Spreadcast
provider_slug: spreadcast-app
schemes: []
scope_count: 3
scope_names:
- posts:write
- posts:publish
- offline_access
scopes:
- description: Make Drafts. Lets the assistant read the signed-in account and the brand kit, design posts and carousels and save them as drafts. This is the default on every new connection.
  flows: []
  scope: posts:write
- description: Make and Publish. In addition to posts:write, lets the assistant schedule a draft, approve a draft or publish a post now. Granted only when the user picks Make and Publish on the consent screen, or turns on Can Publish Posts on an API key.
  flows: []
  scope: posts:publish
- description: Issues a refresh token so the assistant can keep acting after the user leaves the sign-in page. Refresh tokens last 60 days and rotate on every use (per the Social Media MCP Server page).
  flows: []
  scope: offline_access
slug: spreadcast-app-scopes
source_filename: spreadcast-app-scopes.yml
source_heading: OAuth Scopes
source_url: https://spreadcast.app/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://spreadcast.app/.well-known/oauth-authorization-server\nsources:\n- https://spreadcast.app/.well-known/oauth-authorization-server\n- https://spreadcast.app/.well-known/oauth-protected-resource\n- https://spreadcast.app/docs/connect-ai-assistant\n- https://spreadcast.app/tools/social-media-mcp-server\ndocs: https://spreadcast.app/docs/connect-ai-assistant\ndescription: >-\n  Scopes for the Spreadcast remote MCP server (https://spreadcast.app/api/mcp).\n  The two product-facing permission choices on the consent screen --\n  \"Make Drafts\" and \"Make and Publish\" -- map to these OAuth scopes,\n  published in the provider's own Authorization Server Metadata and\n  Protected Resource documents on 2026-12-24.\nscopes:\n- scope: posts:write\n  description: >-\n    Make Drafts. Lets the assistant read the signed-in account and the\n    brand kit, design posts and carousels and save them as drafts.\n    This is the default\
  \ on every new connection.\n  consent_label: Make Drafts\n  listed_in:\n  - /.well-known/oauth-protected-resource\n  - /.well-known/oauth-authorization-server\n- scope: posts:publish\n  description: >-\n    Make and Publish. In addition to posts:write, lets the assistant\n    schedule a draft, approve a draft or publish a post now.\n    Granted only when the user picks Make and Publish on the consent\n    screen, or turns on Can Publish Posts on an API key.\n  consent_label: Make and Publish\n  listed_in:\n  - /.well-known/oauth-protected-resource\n  - /.well-known/oauth-authorization-server\n- scope: offline_access\n  description: >-\n    Issues a refresh token so the assistant can keep acting after the\n    user leaves the sign-in page. Refresh tokens last 60 days and\n    rotate on every use (per the Social Media MCP Server page).\n  listed_in:\n  - /.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/spreadcast-app/scopes/spreadcast-app-scopes.yml
summary_line: 3 scopes
tags:
- Social Media
- Scheduling
- Content Creation
- Marketing
- Automation
- MCP
- App Marketing
token_bound: false
token_urls: []
---
