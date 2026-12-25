---
authorization_urls: []
description: ''
docs: https://www.cloudlabels.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Cloudlabels Scopes
name_suffix: OAuth Scopes
note: Scope names are read from the RFC 9728 protected-resource metadata (HTTP 200). The docs describe the permission model in prose (read-only by default, write/print enabled by an owner or admin, deletion a separate opt-in) but publish no per-scope reference; descriptions below are left to the names only.
oauth_evidence: true
overview: 'Cloudlabels publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Cloudlabels API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Cloudlabels
provider_slug: cloudlabels-io
schemes: []
scope_count: 7
scope_names:
- items.read
- items.write
- items.delete
- profiles.read
- print
- print.org
- offline_access
scopes:
- description: ''
  flows: []
  scope: items.read
- description: ''
  flows: []
  scope: items.write
- description: ''
  flows: []
  scope: items.delete
- description: ''
  flows: []
  scope: profiles.read
- description: ''
  flows: []
  scope: print
- description: ''
  flows: []
  scope: print.org
- description: ''
  flows: []
  scope: offline_access
slug: cloudlabels-io-scopes
source_filename: cloudlabels-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source: https://api.cloudlabels.io/.well-known/oauth-protected-resource

  docs: https://www.cloudlabels.io/mcp/

  note: Scope names are read from the RFC 9728 protected-resource metadata (HTTP 200). The docs describe the permission model in prose (read-only by default, write/print enabled by an owner or admin, deletion a separate opt-in) but publish no per-scope reference; descriptions below are left to the names only.

  scopes:

  - name: items.read

  - name: items.write

  - name: items.delete

  - name: profiles.read

  - name: print

  - name: print.org

  - name: offline_access

  '
source_yaml_url: https://artifacts.apis.io/cloudlabels-io/scopes/cloudlabels-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Labels
- Barcodes
- Label Printing
- QR Codes
- Inventory
- MCP
- Model Context Protocol
token_bound: false
token_urls: []
---
