---
authorization_urls: []
description: ''
docs: https://blogfactory.io/docs/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: BlogFactory Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'BlogFactory publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BlogFactory API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BlogFactory
provider_slug: blogfactory-io
schemes: []
scope_count: 7
scope_names:
- openid
- profile
- email
- offline_access
- content:read
- drafts:write
- publish:draft
scopes:
- description: Standard AuthKit scope requested by OAuth (protected-resource scopes_supported).
  flows: []
  scope: openid
- description: Standard AuthKit scope requested by OAuth.
  flows: []
  scope: profile
- description: Standard AuthKit scope requested by OAuth.
  flows: []
  scope: email
- description: Standard AuthKit scope requested by OAuth (refresh tokens).
  flows: []
  scope: offline_access
- description: Site-bound read capability granted from the approved consent; the only scope the four read-only research tools need.
  flows: []
  scope: content:read
- description: Site-bound draft creation and revision (create_draft, import_drafts, generate_draft, update_draft).
  flows: []
  scope: drafts:write
- description: Site-bound CMS draft delivery (push_to_cms_draft). Live publication is unavailable.
  flows: []
  scope: publish:draft
slug: blogfactory-io-scopes
source_filename: blogfactory-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://blogfactory.io/.well-known/oauth-protected-resource\n- https://github.com/BlogFactoryHQ/blogfactory/blob/main/docs/mcp.md\n- https://blogfactory.io/docs/mcp-research-tools/\ndocs: https://blogfactory.io/docs/mcp/\nscopes:\n- name: openid\n  layer: oauth\n  description: Standard AuthKit scope requested by OAuth (protected-resource scopes_supported).\n- name: profile\n  layer: oauth\n  description: Standard AuthKit scope requested by OAuth.\n- name: email\n  layer: oauth\n  description: Standard AuthKit scope requested by OAuth.\n- name: offline_access\n  layer: oauth\n  description: Standard AuthKit scope requested by OAuth (refresh tokens).\n- name: content:read\n  layer: capability\n  description: Site-bound read capability granted from the approved consent; the only scope the four read-only research tools need.\n- name: drafts:write\n  layer: capability\n  description: Site-bound draft creation and revision (create_draft,\
  \ import_drafts, generate_draft, update_draft).\n- name: publish:draft\n  layer: capability\n  description: Site-bound CMS draft delivery (push_to_cms_draft). Live publication is unavailable.\n"
source_yaml_url: https://artifacts.apis.io/blogfactory-io/scopes/blogfactory-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Content Management
- Content Operations
- SEO
- MCP
- AI Agents
- Open Source
- Blogging
token_bound: false
token_urls: []
---
