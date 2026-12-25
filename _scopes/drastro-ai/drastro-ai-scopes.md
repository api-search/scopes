---
api_specs:
- filename: drastro-ai-public-api-openapi.yml
  format: yaml
  label: DrAstro Public API
  slug: drastro-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drastro-ai/openapi/drastro-ai-public-api-openapi.yml
authorization_urls: []
description: ''
docs: https://drastro.ai/mcp.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: DrAstro Scopes
name_suffix: OAuth Scopes
note: The six scopes match scopes_supported in both the authorization-server and protected-resource metadata (GET, HTTP 200). Tool-to-scope mapping is from the docs "Tools and permissions" table; tool names are documented, not observed from a live tools/list.
oauth_evidence: true
overview: 'DrAstro publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the DrAstro API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DrAstro
provider_slug: drastro-ai
schemes: []
scope_count: 6
scope_names:
- charts:read
- charts:write
- stories:read
- astrologers:read
- chat:read
- chat:write
scopes:
- description: Read saved birth profiles and charts.
  flows: []
  scope: charts:read
- description: Save birth details and calculate a chart.
  flows: []
  scope: charts:write
- description: Retrieve a chart story (missing content may be generated and cached).
  flows: []
  scope: stories:read
- description: List AI astrologer personas.
  flows: []
  scope: astrologers:read
- description: List saved conversations and retrieve conversation messages.
  flows: []
  scope: chat:read
- description: Create a saved conversation and send messages to an AI astrologer.
  flows: []
  scope: chat:write
slug: drastro-ai-scopes
source_filename: drastro-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://drastro.ai/mcp.md\ndocs: https://drastro.ai/mcp.md\napplies_to: https://api.drastro.ai/mcp (account connector MCP server; the calculation API has no scopes)\nscopes_supported_source: https://api.drastro.ai/.well-known/oauth-authorization-server\nscopes:\n- name: charts:read\n  description: Read saved birth profiles and charts.\n  tools: [list_janampatris, get_chart, get_chart_story, start_astrologer_chat]\n- name: charts:write\n  description: Save birth details and calculate a chart.\n  tools: [add_janampatri]\n- name: stories:read\n  description: Retrieve a chart story (missing content may be generated and cached).\n  tools: [get_chart_story]\n- name: astrologers:read\n  description: List AI astrologer personas.\n  tools: [list_astrologers]\n- name: chat:read\n  description: List saved conversations and retrieve conversation messages.\n  tools: [list_conversations, get_conversation]\n- name: chat:write\n  description:\
  \ Create a saved conversation and send messages to an AI astrologer.\n  tools: [start_astrologer_chat, chat_with_astrologer]\nnote: The six scopes match scopes_supported in both the authorization-server and protected-resource metadata (GET, HTTP 200). Tool-to-scope mapping is from the docs \"Tools and permissions\" table; tool names are documented, not observed from a live tools/list.\n"
source_yaml_url: https://artifacts.apis.io/drastro-ai/scopes/drastro-ai-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Astrology
- Vedic Astrology
- Horoscopes
- Birth Charts
- MCP
- AI Agents
token_bound: false
token_urls: []
---
