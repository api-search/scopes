---
authorization_urls: []
description: ''
docs: https://wolfia.com/blog/connect-wolfia-to-claude-and-chatgpt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Wolfia Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Wolfia publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wolfia API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wolfia
provider_slug: wolfia
schemes: []
scope_count: 2
scope_names:
- chat:read
- chat:write
scopes:
- description: Covers tools that read. A client that asks for chat:read alone only gets tools that read.
  flows: []
  scope: chat:read
- description: Covers tools that make changes.
  flows: []
  scope: chat:write
slug: wolfia-scopes
source_filename: wolfia-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Wolfia OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://api.wolfia.com/.well-known/oauth-protected-resource\ndocs: https://wolfia.com/blog/connect-wolfia-to-claude-and-chatgpt\nscopes:\n- name: chat:read\n  description: Covers tools that read. A client that asks for chat:read alone only gets tools that read.\n  evidence: https://wolfia.com/blog/connect-wolfia-to-claude-and-chatgpt\n- name: chat:write\n  description: Covers tools that make changes.\n  evidence: https://wolfia.com/blog/connect-wolfia-to-claude-and-chatgpt\napi_key_scopes:\n  note: 'The Wolfia API also accepts API keys created by an Admin under Settings > Developer > API keys; the docs name key scopes such as \"Trust portal: read\", \"Trust portal: write\" and \"questionnaire write access\", but the full key-scope list is in customer-only docs.'\n  named:\n  - \"Trust portal: read\"\n  - \"Trust portal: write\"\n  source: https://wolfia.com/llms-full.txt\n"
source_yaml_url: https://artifacts.apis.io/wolfia/scopes/wolfia-scopes.yml
summary_line: 2 scopes
tags:
- Security Questionnaires
- Contract Review
- Trust Center
- GRC
- Artificial Intelligence
- MCP
- Compliance
token_bound: false
token_urls: []
---
