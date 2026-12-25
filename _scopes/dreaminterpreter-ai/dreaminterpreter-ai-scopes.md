---
authorization_urls: []
description: ''
docs: https://dreaminterpreter.ai/connect
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Dream Interpreter AI Scopes
name_suffix: OAuth Scopes
note: The only OAuth-protected surface is the dream journal MCP server (https://dreaminterpreter.ai/mcp/journal). Both the protected-resource and authorization-server metadata list a single scope.
oauth_evidence: true
overview: 'Dream Interpreter AI publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dream Interpreter AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dream Interpreter AI
provider_slug: dreaminterpreter-ai
schemes: []
scope_count: 1
scope_names:
- journal
scopes:
- description: Access to the signed-in user's private dream journal through the journal MCP connector (save a dream, list recent dreams, read one back including its interpretation, per the /connect page).
  flows: []
  scope: journal
slug: dreaminterpreter-ai-scopes
source_filename: dreaminterpreter-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Dream Interpreter AI OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://dreaminterpreter.ai/.well-known/oauth-protected-resource\ndocs: https://dreaminterpreter.ai/connect\nnote: The only OAuth-protected surface is the dream journal MCP server (https://dreaminterpreter.ai/mcp/journal).\n  Both the protected-resource and authorization-server metadata list a single scope.\nscopes:\n- name: journal\n  description: Access to the signed-in user's private dream journal through the journal MCP connector (save a\n    dream, list recent dreams, read one back including its interpretation, per the /connect page).\n  resource: https://dreaminterpreter.ai/mcp/journal\n  evidence: https://dreaminterpreter.ai/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/dreaminterpreter-ai/scopes/dreaminterpreter-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- Artificial Intelligence
- Dream Interpretation
- Dream Dictionary
- Consumer Apps
- MCP
- Lifestyle
token_bound: false
token_urls: []
---
