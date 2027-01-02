---
authorization_urls: []
description: ''
docs: https://help.marblism.com/en/articles/18974046-how-to-use-your-ai-employees-in-claude-chatgpt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Marblism Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Marblism publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Marblism API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Marblism
provider_slug: marblism
schemes: []
scope_count: 1
scope_names:
- marblism
scopes:
- description: Grants the MCP client access to the signed-in user's AI Employees in the workspaces the user ticks during OAuth consent. The app can list AI Employees, send them work and collect their replies via the three MCP tools; actions inside connected apps (e.g. sending an email, updating a CRM record) follow the integration's own Marblism permission (Always allow / Ask every time / Auto / Never allow).
  flows: []
  scope: marblism
slug: marblism-scopes
source_filename: marblism-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://ai.marblism.com/.well-known/oauth-protected-resource\ndocs: https://help.marblism.com/en/articles/18974046-how-to-use-your-ai-employees-in-claude-chatgpt\nname: Marblism OAuth scopes\nsummary: |\n  Marblism's remote MCP connector advertises a single OAuth scope, \"marblism\",\n  which stands for the whole connector. Granular authorization happens at\n  consent time: the user picks the workspaces the connected app can reach, and\n  the app can only reach the AI Employees of those workspaces. There is no\n  separate scope per AI Employee, per tool or per integration.\nscopes:\n- name: marblism\n  description: |\n    Grants the MCP client access to the signed-in user's AI Employees in the\n    workspaces the user ticks during OAuth consent. The app can list AI\n    Employees, send them work and collect their replies via the three MCP\n    tools; actions inside connected apps (e.g. sending an email, updating a\n    CRM\
  \ record) follow the integration's own Marblism permission (Always\n    allow / Ask every time / Auto / Never allow).\n  advertised_in:\n  - https://ai.marblism.com/.well-known/oauth-protected-resource\n  - https://ai.marblism.com/.well-known/oauth-authorization-server\nnotes:\n- Workspace selection at consent time is the practical scoping mechanism,\n  documented at\n  https://help.marblism.com/en/articles/18974046-how-to-use-your-ai-employees-in-claude-chatgpt\n"
source_yaml_url: https://artifacts.apis.io/marblism/scopes/marblism-scopes.yml
summary_line: 1 scope
tags:
- AI Employees
- AI Agents
- Automation
- Small Business
- Marketing
- Sales
- SEO
- Customer Service
- Workflow Automation
- Y Combinator
token_bound: false
token_urls: []
---
