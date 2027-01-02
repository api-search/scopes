---
authorization_urls: []
description: ''
docs: https://docs.corefeeds.io/ai/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: CoreFeeds Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CoreFeeds publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CoreFeeds API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CoreFeeds
provider_slug: corefeeds-io
schemes: []
scope_count: 3
scope_names:
- read
- write
- openid
scopes:
- description: Read access for AI clients (scopes_supported in the MCP protected-resource metadata).
  flows: []
  scope: read
- description: Change access for AI clients; effective only when the organization ticks "Allow AI clients to make changes".
  flows: []
  scope: write
- description: OpenID Connect identity (authorization server metadata only).
  flows: []
  scope: openid
slug: corefeeds-io-scopes
source_filename: corefeeds-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: CoreFeeds OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://api.corefeeds.io/.well-known/oauth-authorization-server\ndocs: https://docs.corefeeds.io/ai/\nscopes:\n- name: read\n  description: Read access for AI clients (scopes_supported in the MCP protected-resource metadata).\n- name: write\n  description: Change access for AI clients; effective only when the organization ticks \"Allow AI clients to make changes\".\n- name: openid\n  description: OpenID Connect identity (authorization server metadata only).\n"
source_yaml_url: https://artifacts.apis.io/corefeeds-io/scopes/corefeeds-io-scopes.yml
summary_line: 3 scopes
tags:
- Product Feeds
- E-Commerce
- Google Shopping
- Marketplace
- MCP
- Catalog Management
- AI Agents
- Marketing
token_bound: false
token_urls: []
---
