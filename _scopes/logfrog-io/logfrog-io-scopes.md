---
api_specs:
- filename: logfrog-io-openapi-generated.yml
  format: yaml
  label: LogFrog Ingest and Widget HTTP API
  slug: logfrog-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logfrog-io/openapi/_ae-authored/logfrog-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://logfrog.io/docs/cli
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: LogFrog Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'LogFrog publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LogFrog API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LogFrog
provider_slug: logfrog-io
schemes: []
scope_count: 2
scope_names:
- telemetry:read
- source-maps:write
scopes:
- description: Read project telemetry over the hosted MCP server; the scope the MCP endpoint challenges for in its WWW-Authenticate header.
  flows: []
  scope: telemetry:read
- description: Upload private source maps; the CLI authenticates via browser OAuth scoped strictly to source-maps:write.
  flows: []
  scope: source-maps:write
slug: logfrog-io-scopes
source_filename: logfrog-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://api.logfrog.io/.well-known/oauth-protected-resource/api/mcp\n- https://api.logfrog.io/.well-known/oauth-authorization-server\ndocs: https://logfrog.io/docs/cli\nscopes:\n- name: telemetry:read\n  description: Read project telemetry over the hosted MCP server; the scope the MCP endpoint challenges for in its\n    WWW-Authenticate header.\n- name: source-maps:write\n  description: Upload private source maps; the CLI authenticates via browser OAuth scoped strictly to source-maps:write.\n"
source_yaml_url: https://artifacts.apis.io/logfrog-io/scopes/logfrog-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Analytics
- Session Replay
- Error Tracking
- Observability
- Logging
- MCP
- AI Agents
token_bound: false
token_urls: []
---
