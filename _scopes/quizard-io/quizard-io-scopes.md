---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Quizard Scopes
name_suffix: OAuth Scopes
note: Scope read from the protected-resource and authorization-server metadata of the MCP server; no scope reference page is published.
oauth_evidence: true
overview: 'Quizard publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Quizard API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Quizard
provider_slug: quizard-io
schemes: []
scope_count: 1
scope_names:
- mcp:use
scopes:
- description: Access to the Quizard MCP server (https://app.quizard.io/mcp/quizard) on behalf of the signed-in student. The integrations page says the user chooses "what the assistant may do" at sign-in; finer permissions are not published as scopes.
  flows: []
  scope: mcp:use
slug: quizard-io-scopes
source_filename: quizard-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Quizard OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://app.quizard.io/.well-known/oauth-protected-resource\nnote: Scope read from the protected-resource and authorization-server metadata of the MCP server; no scope reference page is published.\nscopes:\n- name: mcp:use\n  description: Access to the Quizard MCP server (https://app.quizard.io/mcp/quizard) on behalf of the signed-in student. The integrations page says the user chooses \"what the assistant may do\" at sign-in; finer permissions are not published as scopes.\n  applies_to: https://app.quizard.io/mcp/quizard\n"
source_yaml_url: https://artifacts.apis.io/quizard-io/scopes/quizard-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Education
- EdTech
- Flashcards
- Study Tools
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
