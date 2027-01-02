---
api_specs:
- filename: findyourcareer-io-openapi-generated.yml
  format: yaml
  label: Find Your Career Job Search API
  slug: job-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findyourcareer-io/openapi/_ae-authored/findyourcareer-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Find Your Career Scopes
name_suffix: OAuth Scopes
note: The REST Job Search API uses API keys, not OAuth scopes.
oauth_evidence: true
overview: 'Find Your Career publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Find Your Career API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Find Your Career
provider_slug: findyourcareer-io
schemes: []
scope_count: 2
scope_names:
- fyc:jobs:read
- fyc:usage:read
scopes:
- description: Read job listings and job details through the MCP server (named in scopes_supported; the provider publishes no per-scope description).
  flows: []
  scope: fyc:jobs:read
- description: Read the account's job allowance through the MCP server (named in scopes_supported; the provider publishes no per-scope description).
  flows: []
  scope: fyc:usage:read
slug: findyourcareer-io-scopes
source_filename: findyourcareer-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://findyourcareer.io/.well-known/oauth-protected-resource\napplies_to: Find Your Career MCP Server (https://findyourcareer.io/mcp)\nauthorization_server: https://clerk.findyourcareer.io\nscopes:\n- name: fyc:jobs:read\n  description: Read job listings and job details through the MCP server (named in scopes_supported; the provider publishes no per-scope description).\n- name: fyc:usage:read\n  description: Read the account's job allowance through the MCP server (named in scopes_supported; the provider publishes no per-scope description).\nnote: The REST Job Search API uses API keys, not OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/findyourcareer-io/scopes/findyourcareer-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Job
- Job Search
- Recruiting
- Labor Market Data
- MCP
token_bound: false
token_urls: []
---
