---
api_specs:
- filename: kino-ai-bins-api-openapi.yml
  format: yaml
  label: Kino AI Bins API
  slug: kino-ai-bins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kino-ai/openapi/kino-ai-bins-api-openapi.yml
- filename: kino-ai-imports-api-openapi.yml
  format: yaml
  label: Kino AI Imports API
  slug: kino-ai-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kino-ai/openapi/kino-ai-imports-api-openapi.yml
authorization_urls: []
description: ''
docs: https://kino.ai/docs/api/create-import
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Kino AI Scopes
name_suffix: OAuth Scopes
note: These are scopes on Kino organization API keys (bearer tokens created in Settings → API and bound to a destination media bin), not OAuth 2.0 scopes; the OpenAPI declares only an http bearer scheme. The remote MCP server at mcp.kino.ai uses an interactive Kino sign-in whose scopes are not documented.
oauth_evidence: true
overview: 'Kino AI publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kino AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kino AI
provider_slug: kino-ai
schemes: []
scope_count: 2
scope_names:
- imports:write
- imports:read
scopes:
- description: Queue a copy of one file from an HTTPS URL into the bin assigned to the key.
  flows: []
  scope: imports:write
- description: Read the status of an import into the key's destination bin.
  flows: []
  scope: imports:read
slug: kino-ai-scopes
source_filename: kino-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://kino.ai/docs/api/llms-full.txt\ndocs: https://kino.ai/docs/api/create-import\nnote: These are scopes on Kino organization API keys (bearer tokens created in Settings → API and bound to a destination media bin), not OAuth 2.0 scopes; the OpenAPI declares only an http bearer scheme. The remote MCP server at mcp.kino.ai uses an interactive Kino sign-in whose scopes are not documented.\nscopes:\n- name: imports:write\n  description: Queue a copy of one file from an HTTPS URL into the bin assigned to the key.\n  operations: [createMediaImport]\n  evidence: '\"The key needs the `imports:write` scope.\" (https://kino.ai/docs/api/create-import)'\n- name: imports:read\n  description: Read the status of an import into the key's destination bin.\n  operations: [getMediaImport]\n  evidence: '\"The key needs the `imports:read` scope for the destination bin.\" (https://kino.ai/docs/api/get-import)'\n"
source_yaml_url: https://artifacts.apis.io/kino-ai/scopes/kino-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Video Editing
- Artificial Intelligence
- Media Management
- Collaboration
- AI Agents
- MCP
token_bound: false
token_urls: []
---
