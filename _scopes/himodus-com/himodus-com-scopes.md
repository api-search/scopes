---
authorization_urls: []
description: ''
docs: https://ai.himodus.com/docs/mcp-connector
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Modus Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Modus publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Modus API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Modus
provider_slug: himodus-com
schemes: []
scope_count: 2
scope_names:
- modus.read
- modus.act
scopes:
- description: Reports, leads, appointments and conversations, plus drafting messages.
  flows: []
  scope: modus.read
- description: Send owner-approved text messages. Requested separately and only granted to verified apps; step-up is supported (HTTP 403 insufficient_scope).
  flows: []
  scope: modus.act
slug: himodus-com-scopes
source_filename: himodus-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://ai.himodus.com/docs/mcp-connector\ndocs: https://ai.himodus.com/docs/mcp-connector\nscopes:\n- name: modus.read\n  description: 'Reports, leads, appointments and conversations, plus drafting messages.'\n- name: modus.act\n  description: 'Send owner-approved text messages. Requested separately and only granted to verified apps; step-up is supported (HTTP 403 insufficient_scope).'\n  tools: [send_follow_up, book_appointment, move_appointment, cancel_appointment]\n"
source_yaml_url: https://artifacts.apis.io/himodus-com/scopes/himodus-com-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Artificial Intelligence
- Sales Automation
- Lead Management
- Small Business
- Fitness
- Wellness
- MCP
token_bound: false
token_urls: []
---
