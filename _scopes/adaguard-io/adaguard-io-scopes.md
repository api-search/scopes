---
api_specs:
- filename: adaguard-io-badges-api-openapi.yml
  format: yaml
  label: ADAGuard Badges API
  slug: adaguard-io-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaguard-io/openapi/adaguard-io-badges-api-openapi.yml
- filename: adaguard-io-public-api-v1-api-openapi.yml
  format: yaml
  label: ADAGuard Public API v1 API
  slug: adaguard-io-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adaguard-io/openapi/adaguard-io-public-api-v1-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.adaguard.io/docs/ai-app
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ADAGuard Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ADAGuard publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ADAGuard API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ADAGuard
provider_slug: adaguard-io
schemes: []
scope_count: 5
scope_names:
- scans:write
- scans:delete
- read
- checks
- offline_access
scopes:
- description: Required to start a scan (POST /v1/scan), per the documented 403 example.
  flows: []
  scope: scans:write
- description: 'Required by DELETE /v1/scan/{scan_id} ("Requires scope: scans:delete").'
  flows: []
  scope: scans:delete
- description: Read your checks and results (always granted).
  flows: []
  scope: read
- description: Run checks (can be unticked at consent).
  flows: []
  scope: checks
- description: Listed in scopes_supported at https://api.adaguard.io/.well-known/oauth-authorization-server/ai (refresh tokens).
  flows: []
  scope: offline_access
slug: adaguard-io-scopes
source_filename: adaguard-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.adaguard.io/llms-full.txt\ndocs: https://www.adaguard.io/docs/ai-app\nname: ADAGuard scopes\nscopes:\n  - name: scans:write\n    surface: REST API key\n    description: Required to start a scan (POST /v1/scan), per the documented 403 example.\n  - name: scans:delete\n    surface: REST API key\n    description: 'Required by DELETE /v1/scan/{scan_id} (\"Requires scope: scans:delete\").'\n  - name: read\n    surface: MCP OAuth\n    description: Read your checks and results (always granted).\n  - name: checks\n    surface: MCP OAuth\n    description: Run checks (can be unticked at consent).\n  - name: offline_access\n    surface: MCP OAuth\n    description: Listed in scopes_supported at https://api.adaguard.io/.well-known/oauth-authorization-server/ai (refresh tokens).\n"
source_yaml_url: https://artifacts.apis.io/adaguard-io/scopes/adaguard-io-scopes.yml
summary_line: 5 scopes
tags:
- Accessibility
- Compliance
- Web Accessibility Testing
- ADA
- WCAG
- Software-as-a-Service
- E-Commerce
- Developer Tools
- MCP
token_bound: false
token_urls: []
---
