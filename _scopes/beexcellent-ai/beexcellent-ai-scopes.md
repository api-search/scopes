---
authorization_urls: []
description: ''
docs: https://beexcellent.ai/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Excellent Scopes
name_suffix: OAuth Scopes
note: Scope names come from scopes_supported in the served OAuth metadata; the labels and descriptions from the consent-screen section of the connector reference. Whatever the scope, every call is also checked against the person's role in Excellent.
oauth_evidence: true
overview: 'Excellent publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Excellent API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Excellent
provider_slug: beexcellent-ai
schemes: []
scope_count: 3
scope_names:
- read
- draft
- operate
scopes:
- description: Lets the assistant answer questions from your data. Always included.
  flows: []
  scope: read
- description: Additionally lets it stage drafts for your review ("Also allow drafts" on the consent screen).
  flows: []
  scope: draft
- description: Additionally lets it make changes you can undo, and includes drafting ("...and make changes you can undo" on the consent screen).
  flows: []
  scope: operate
slug: beexcellent-ai-scopes
source_filename: beexcellent-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://beexcellent.ai/.well-known/oauth-authorization-server\n- https://beexcellent.ai/.well-known/oauth-protected-resource/api/mcp\n- https://beexcellent.ai/mcp\ndocs: https://beexcellent.ai/mcp\nscopes:\n- name: read\n  label: Read\n  description: Lets the assistant answer questions from your data. Always included.\n  tools_documented: 33\n- name: draft\n  label: Draft\n  description: Additionally lets it stage drafts for your review (\"Also allow drafts\" on the consent screen).\n  tools_documented: 26\n- name: operate\n  label: Change\n  description: Additionally lets it make changes you can undo, and includes drafting (\"...and make changes you can\n    undo\" on the consent screen).\n  tools_documented: 49\nnote: Scope names come from scopes_supported in the served OAuth metadata; the labels and descriptions from the\n  consent-screen section of the connector reference. Whatever the scope, every call is also checked\
  \ against the\n  person's role in Excellent.\n"
source_yaml_url: https://artifacts.apis.io/beexcellent-ai/scopes/beexcellent-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Restaurant
- Hospitality
- Event
- Private Dining
- Staff Training
- MCP
- Artificial Intelligence
- Software-as-a-Service
token_bound: false
token_urls: []
---
