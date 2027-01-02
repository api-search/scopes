---
api_specs:
- filename: pools-fka-withfriends-openapi-generated.yml
  format: yaml
  label: Pools Public Events API
  slug: pools-public-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pools-fka-withfriends/openapi/_ae-authored/pools-fka-withfriends-openapi-generated.yml
- filename: pools-fka-withfriends-openapi-generated.yml
  format: yaml
  label: Pools Organization Events API
  slug: pools-organization-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pools-fka-withfriends/openapi/_ae-authored/pools-fka-withfriends-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://pools.events/ai/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Pools Scopes
name_suffix: OAuth Scopes
note: Scopes read from the RFC 9728 protected-resource metadata Pools serves for its MCP server and its ChatGPT MCP resource. The docs also name pools:splash as a separate consent for linked ChatGPT connections.
oauth_evidence: true
overview: 'Pools publishes 38 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pools API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pools
provider_slug: pools-fka-withfriends
schemes: []
scope_count: 38
scope_names:
- profile
- events:read
- events:write
- org:reports
- pools:read
- pools:write
- org:self
- org:manage
- org:collaboration
- org:messaging
- org:actions
- org:research
- org:gallery
- org:support
- org:community
- org:fundraising
- org:team
- org:instagram
- org:pool_newsletters
- org:publish
- org:cohost_events
- org:cohost_guests
- org:guests
- org:roster
- org:tickets
- org:promotions
- org:ad_help
- org:listing_ai
- org:member_requests
- org:members
- org:payouts
- org:designs
- designs:write
- posters:write
- reports:read
- newsletters:read
- newsletters:write
- pools:splash
scopes:
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: events:read
- description: ''
  flows: []
  scope: events:write
- description: ''
  flows: []
  scope: org:reports
- description: ''
  flows: []
  scope: pools:read
- description: ''
  flows: []
  scope: pools:write
- description: ''
  flows: []
  scope: org:self
- description: ''
  flows: []
  scope: org:manage
- description: ''
  flows: []
  scope: org:collaboration
- description: ''
  flows: []
  scope: org:messaging
- description: ''
  flows: []
  scope: org:actions
- description: ''
  flows: []
  scope: org:research
- description: ''
  flows: []
  scope: org:gallery
- description: ''
  flows: []
  scope: org:support
- description: ''
  flows: []
  scope: org:community
- description: ''
  flows: []
  scope: org:fundraising
- description: ''
  flows: []
  scope: org:team
- description: ''
  flows: []
  scope: org:instagram
- description: ''
  flows: []
  scope: org:pool_newsletters
- description: ''
  flows: []
  scope: org:publish
- description: ''
  flows: []
  scope: org:cohost_events
- description: ''
  flows: []
  scope: org:cohost_guests
- description: ''
  flows: []
  scope: org:guests
- description: ''
  flows: []
  scope: org:roster
- description: ''
  flows: []
  scope: org:tickets
- description: ''
  flows: []
  scope: org:promotions
- description: ''
  flows: []
  scope: org:ad_help
- description: ''
  flows: []
  scope: org:listing_ai
- description: ''
  flows: []
  scope: org:member_requests
- description: ''
  flows: []
  scope: org:members
- description: ''
  flows: []
  scope: org:payouts
- description: ''
  flows: []
  scope: org:designs
- description: ''
  flows: []
  scope: designs:write
- description: ''
  flows: []
  scope: posters:write
- description: ''
  flows: []
  scope: reports:read
- description: ''
  flows: []
  scope: newsletters:read
- description: ''
  flows: []
  scope: newsletters:write
- description: ''
  flows: []
  scope: pools:splash
slug: pools-fka-withfriends-scopes
source_filename: pools-fka-withfriends-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://pools.events/.well-known/oauth-protected-resource/mcp\n- https://pools.events/.well-known/oauth-protected-resource\ndocs: https://pools.events/ai/\nnote: Scopes read from the RFC 9728 protected-resource metadata Pools serves for its MCP server and its ChatGPT MCP resource.\n  The docs also name pools:splash as a separate consent for linked ChatGPT connections.\nscopes:\n- name: profile\n  resource: https://pools.events/mcp/\n- name: events:read\n  resource: https://pools.events/mcp/\n- name: events:write\n  resource: https://pools.events/mcp/\n- name: org:reports\n  resource: https://pools.events/mcp/\n- name: pools:read\n  resource: https://pools.events/mcp/\n- name: pools:write\n  resource: https://pools.events/mcp/\n- name: org:self\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:manage\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:collaboration\n  resource: https://pools.events/chatgpt/mcp/\n\
  - name: org:messaging\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:actions\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:research\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:gallery\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:support\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:community\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:fundraising\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:team\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:instagram\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:pool_newsletters\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:publish\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:cohost_events\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:cohost_guests\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:guests\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:roster\n\
  \  resource: https://pools.events/chatgpt/mcp/\n- name: org:tickets\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:promotions\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:ad_help\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:listing_ai\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:member_requests\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:members\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:payouts\n  resource: https://pools.events/chatgpt/mcp/\n- name: org:designs\n  resource: https://pools.events/chatgpt/mcp/\n- name: designs:write\n  resource: https://pools.events/chatgpt/mcp/\n- name: posters:write\n  resource: https://pools.events/chatgpt/mcp/\n- name: reports:read\n  resource: https://pools.events/chatgpt/mcp/\n- name: newsletters:read\n  resource: https://pools.events/chatgpt/mcp/\n- name: newsletters:write\n  resource: https://pools.events/chatgpt/mcp/\n- name: pools:splash\n  resource: https://pools.events/chatgpt/mcp/\n"
source_yaml_url: https://artifacts.apis.io/pools-fka-withfriends/scopes/pools-fka-withfriends-scopes.yml
summary_line: 38 scopes
tags:
- Company
- Event
- Ticketing
- Membership
- Community
- MCP
- Non-Profit
- Arts
token_bound: false
token_urls: []
---
