---
api_specs:
- filename: simplejacks-ai-guides-api-openapi.yml
  format: yaml
  label: Simple Jacks Guides API
  slug: simplejacks-ai-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-guides-api-openapi.yml
- filename: simplejacks-ai-routing-api-openapi.yml
  format: yaml
  label: Simple Jacks Routing API
  slug: simplejacks-ai-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-routing-api-openapi.yml
- filename: simplejacks-ai-search-api-openapi.yml
  format: yaml
  label: Simple Jacks Search API
  slug: simplejacks-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-search-api-openapi.yml
- filename: simplejacks-ai-sources-api-openapi.yml
  format: yaml
  label: Simple Jacks Sources API
  slug: simplejacks-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplejacks-ai/openapi/simplejacks-ai-sources-api-openapi.yml
authorization_urls: []
description: ''
docs: https://simplejacks.ai/developers/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Simple Jacks Scopes
name_suffix: OAuth Scopes
note: 'Applies only to authenticated Pro workspace connectors: "Authenticated Pro workspace connectors use Clerk OAuth 2.1 when enabled." The public API and hubs need no token.'
oauth_evidence: true
overview: 'Simple Jacks publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Simple Jacks API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Simple Jacks
provider_slug: simplejacks-ai
schemes: []
scope_count: 3
scope_names:
- openid
- profile
- email
scopes:
- description: OpenID Connect sign-in (scopes_supported in RFC 9728 metadata)
  flows: []
  scope: openid
- description: Basic profile (scopes_supported in RFC 9728 metadata)
  flows: []
  scope: profile
- description: Email address (scopes_supported in RFC 9728 metadata)
  flows: []
  scope: email
slug: simplejacks-ai-scopes
source_filename: simplejacks-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://simplejacks.ai/.well-known/oauth-protected-resource\ndocs: https://simplejacks.ai/developers/\nauthorization_server: https://clerk.simplejacks.ai\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported in RFC 9728 metadata)\n- name: profile\n  description: Basic profile (scopes_supported in RFC 9728 metadata)\n- name: email\n  description: Email address (scopes_supported in RFC 9728 metadata)\nnote: 'Applies only to authenticated Pro workspace connectors: \"Authenticated Pro workspace connectors use Clerk OAuth 2.1 when enabled.\" The public API and hubs need no token.'\n"
source_yaml_url: https://artifacts.apis.io/simplejacks-ai/scopes/simplejacks-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Tax
- Accounting
- Sales Tax
- California
- Software Tax
- MCP
- Agent Skills
- Guides
- Bookkeeping
token_bound: false
token_urls: []
---
