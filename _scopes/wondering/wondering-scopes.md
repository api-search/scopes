---
authorization_urls: []
description: ''
docs: https://wondering.app/docs/ai-assistants
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Wondering Scopes
name_suffix: OAuth Scopes
note: Scope names come from scopes_supported in the protected-resource and authorization-server metadata; descriptions are quoted from docs/ai-assistants; tool-to-scope mapping is the Access column of https://wondering.app/docs/mcp.
oauth_evidence: true
overview: 'Wondering publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wondering API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wondering
provider_slug: wondering
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: 'Read: your courses and lessons, the review questions that are due, and your learner memory when it is turned on.'
  flows: []
  scope: read
- description: 'Write: create courses, add lessons to your courses, save what you learn, record your review answers, and make lesson videos.'
  flows: []
  scope: write
slug: wondering-scopes
source_filename: wondering-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://wondering.app/.well-known/oauth-protected-resource\ndocs: https://wondering.app/docs/ai-assistants\nscopes:\n- name: read\n  description: 'Read: your courses and lessons, the review questions that are due, and your learner memory when it is turned on.'\n  tools: [get_learning_summary, get_learning_activity, get_course, get_lesson]\n- name: write\n  description: 'Write: create courses, add lessons to your courses, save what you learn, record your review answers, and make lesson videos.'\n  tools: [create_course, insert_lesson]\nnote: Scope names come from scopes_supported in the protected-resource and authorization-server metadata; descriptions are quoted from docs/ai-assistants; tool-to-scope mapping is the Access column of https://wondering.app/docs/mcp.\n"
source_yaml_url: https://artifacts.apis.io/wondering/scopes/wondering-scopes.yml
summary_line: 2 scopes
tags:
- Personalized Learning
- AI Tutor
- Spaced Repetition
- Education
- Microlearning
- MCP
- Mobile App
token_bound: false
token_urls: []
---
