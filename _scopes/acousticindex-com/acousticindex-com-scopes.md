---
api_specs:
- filename: acousticindex-com-materials-api-openapi.yml
  format: yaml
  label: Acoustic Index Materials API
  slug: acousticindex-com-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acousticindex-com/openapi/acousticindex-com-materials-api-openapi.yml
authorization_urls: []
description: ''
docs: https://acousticindex.com/api/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Acoustic Index Scopes
name_suffix: OAuth Scopes
note: The Read API uses opaque Bearer API keys with no scopes. OAuth scopes apply to the MCP server (resource https://acousticindex.com/api/mcp/v1), whose protected-resource metadata names the Supabase authorization server https://kwimdsxlxxurmdaivhsj.supabase.co/auth/v1. The docs state "requested scopes are email and profile."
oauth_evidence: true
overview: 'Acoustic Index publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Acoustic Index API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Acoustic Index
provider_slug: acousticindex-com
schemes: []
scope_count: 2
scope_names:
- email
- profile
scopes:
- description: The user's email address, requested when the MCP client connects an Acoustic Index account.
  flows: []
  scope: email
- description: Basic profile claims, requested when the MCP client connects an Acoustic Index account.
  flows: []
  scope: profile
slug: acousticindex-com-scopes
source_filename: acousticindex-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource:\n- https://acousticindex.com/.well-known/oauth-protected-resource\n- https://acousticindex.com/api/mcp\ndocs: https://acousticindex.com/api/mcp\nnote: The Read API uses opaque Bearer API keys with no scopes. OAuth scopes apply to the MCP server (resource https://acousticindex.com/api/mcp/v1), whose protected-resource metadata names the Supabase authorization server https://kwimdsxlxxurmdaivhsj.supabase.co/auth/v1. The docs state \"requested scopes are email and profile.\"\nresource: https://acousticindex.com/api/mcp/v1\nscopes:\n- name: email\n  description: The user's email address, requested when the MCP client connects an Acoustic Index account.\n  applies_to: MCP server (account tools save_room, share_room, list_rooms, get_product)\n- name: profile\n  description: Basic profile claims, requested when the MCP client connects an Acoustic Index account.\n  applies_to: MCP server (account tools save_room, share_room, list_rooms,\
  \ get_product)\n"
source_yaml_url: https://artifacts.apis.io/acousticindex-com/scopes/acousticindex-com-scopes.yml
summary_line: 2 scopes
tags:
- Acoustics
- Building Materials
- Architecture
- Construction
- Room Acoustics
- Material Data
- MCP
- Company
token_bound: false
token_urls: []
---
