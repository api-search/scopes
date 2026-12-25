---
api_specs:
- filename: traceroot-account-api-openapi.yml
  format: yaml
  label: TraceRoot Account API
  slug: traceroot-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-account-api-openapi.yml
- filename: traceroot-alerts-api-openapi.yml
  format: yaml
  label: TraceRoot Alerts API
  slug: traceroot-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-alerts-api-openapi.yml
- filename: traceroot-dashboards-api-openapi.yml
  format: yaml
  label: TraceRoot Dashboards API
  slug: traceroot-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-dashboards-api-openapi.yml
- filename: traceroot-detectors-api-openapi.yml
  format: yaml
  label: TraceRoot Detectors API
  slug: traceroot-detectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-detectors-api-openapi.yml
- filename: traceroot-labels-api-openapi.yml
  format: yaml
  label: TraceRoot Labels API
  slug: traceroot-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-labels-api-openapi.yml
- filename: traceroot-loops-api-openapi.yml
  format: yaml
  label: TraceRoot Loops API
  slug: traceroot-loops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-loops-api-openapi.yml
- filename: traceroot-offline-eval-api-openapi.yml
  format: yaml
  label: TraceRoot Offline Eval API
  slug: traceroot-offline-eval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-offline-eval-api-openapi.yml
- filename: traceroot-sessions-api-openapi.yml
  format: yaml
  label: TraceRoot Sessions API
  slug: traceroot-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-sessions-api-openapi.yml
- filename: traceroot-signals-api-openapi.yml
  format: yaml
  label: TraceRoot Signals API
  slug: traceroot-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-signals-api-openapi.yml
- filename: traceroot-sql-api-openapi.yml
  format: yaml
  label: TraceRoot SQL API
  slug: traceroot-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-sql-api-openapi.yml
- filename: traceroot-traces-api-openapi.yml
  format: yaml
  label: TraceRoot Traces API
  slug: traceroot-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-traces-api-openapi.yml
- filename: traceroot-whoami-api-openapi.yml
  format: yaml
  label: TraceRoot Whoami API
  slug: traceroot-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-whoami-api-openapi.yml
- filename: traceroot-widgets-api-openapi.yml
  format: yaml
  label: TraceRoot Widgets API
  slug: traceroot-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traceroot/openapi/traceroot-widgets-api-openapi.yml
authorization_urls: []
description: ''
docs: https://traceroot.ai/docs/mcp/get-started
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: TraceRoot Scopes
name_suffix: OAuth Scopes
note: The REST API declares only HTTP bearer auth (no oauth2 securityScheme); API keys carry access levels (Ingest, Read only, Admin) rather than scopes, per https://traceroot.ai/docs/api-reference/authentication. OAuth scopes apply to the remote MCP server. Protected-resource metadata (HTTP 200, 2026-12-24) lists scopes_supported [mcp:read, offline_access] with authorization server https://app.traceroot.ai/api/auth; an unauthenticated GET of /mcp returned 401 with WWW-Authenticate scope="mcp:read offline_access".
oauth_evidence: true
overview: 'TraceRoot publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the TraceRoot API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TraceRoot
provider_slug: traceroot
schemes: []
scope_count: 2
scope_names:
- mcp:read
- offline_access
scopes:
- description: Read-only access to the one project the user picks when connecting (the docs describe the MCP server as read-only for your data).
  flows: []
  scope: mcp:read
- description: Standard OAuth scope for refresh tokens; listed in scopes_supported, not described further in the docs.
  flows: []
  scope: offline_access
slug: traceroot-scopes
source_filename: traceroot-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.traceroot.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://traceroot.ai/docs/mcp/get-started\nnote: The REST API declares only HTTP bearer auth (no oauth2 securityScheme); API keys carry access levels (Ingest, Read only, Admin) rather than scopes, per https://traceroot.ai/docs/api-reference/authentication. OAuth scopes apply to the remote MCP server. Protected-resource metadata (HTTP 200, 2026-12-24) lists scopes_supported [mcp:read, offline_access] with authorization server https://app.traceroot.ai/api/auth; an unauthenticated GET of /mcp returned 401 with WWW-Authenticate scope=\"mcp:read offline_access\".\nscopes:\n- name: mcp:read\n  surface: MCP server (https://mcp.traceroot.ai/mcp)\n  description: Read-only access to the one project the user picks when connecting (the docs describe the MCP server as read-only for your data).\n- name: offline_access\n  surface: MCP server (https://mcp.traceroot.ai/mcp)\n\
  \  description: Standard OAuth scope for refresh tokens; listed in scopes_supported, not described further in the docs.\n"
source_yaml_url: https://artifacts.apis.io/traceroot/scopes/traceroot-scopes.yml
summary_line: 2 scopes
tags:
- Company
- AI Agents
- Observability
- Tracing
- LLM Evaluation
- Root Cause Analysis
- Open Source
- Developer Tools
token_bound: false
token_urls: []
---
