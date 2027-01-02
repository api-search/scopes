---
api_specs:
- filename: noveum-ai-openapi.yml
  format: yaml
  label: Noveum API
  slug: noveum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noveum-ai/openapi/noveum-ai-openapi.yml
authorization_urls: []
description: ''
docs: https://noveum.ai/en/docs/platform/mcp-server-reference
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Noveum Scopes
name_suffix: OAuth Scopes
note: Also advertised in scopes_supported of https://noveum.ai/.well-known/oauth-protected-resource/api/mcp (HTTP 200, 2026-12-22). Scopes narrow access; the user's organization role still applies.
oauth_evidence: true
overview: 'Noveum publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Noveum API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Noveum
provider_slug: noveum-ai
schemes: []
scope_count: 3
scope_names:
- noveum.read
- noveum.write
- noveum.execute
scopes:
- description: Read projects, traces, datasets, evals, and reports
  flows: []
  scope: noveum.read
- description: Create, update, and delete workspace resources such as projects, datasets, and jobs
  flows: []
  scope: noveum.write
- description: Start or publish jobs and automations, including ETL, evaluations, NovaPilot, and NovaSynth
  flows: []
  scope: noveum.execute
slug: noveum-ai-scopes
source_filename: noveum-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-22''

  method: searched

  source: https://noveum.ai/en/docs/platform/mcp-server-reference

  docs: https://noveum.ai/en/docs/platform/mcp-server-reference

  name: Noveum OAuth scopes

  scopes:

  - {name: noveum.read, description: ''Read projects, traces, datasets, evals, and reports''}

  - {name: noveum.write, description: ''Create, update, and delete workspace resources such as projects, datasets, and jobs''}

  - {name: noveum.execute, description: ''Start or publish jobs and automations, including ETL, evaluations, NovaPilot, and NovaSynth''}

  note: Also advertised in scopes_supported of https://noveum.ai/.well-known/oauth-protected-resource/api/mcp (HTTP 200, 2026-12-22). Scopes narrow access; the user''s organization role still applies.

  '
source_yaml_url: https://artifacts.apis.io/noveum-ai/scopes/noveum-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Artificial Intelligence
- Evaluation
- Observability
- Enterprise
token_bound: false
token_urls: []
---
