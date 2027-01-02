---
authorization_urls: []
description: ''
docs: https://docs.edgebook.io/integrations/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: EdgeBook Scopes
name_suffix: OAuth Scopes
note: A client that requests no specific scopes gets read, write, and image access. Archive access is never granted by default.
oauth_evidence: true
overview: 'EdgeBook publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EdgeBook API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EdgeBook
provider_slug: edgebook-io
schemes: []
scope_count: 4
scope_names:
- edgebook:read
- edgebook:write
- edgebook:images
- edgebook:archive
scopes:
- description: Read journal entries and trading configuration
  flows: []
  scope: edgebook:read
- description: Create and update entries
  flows: []
  scope: edgebook:write
- description: Upload and retrieve chart images
  flows: []
  scope: edgebook:images
- description: Archive trades. Must be requested explicitly and approved separately
  flows: []
  scope: edgebook:archive
slug: edgebook-io-scopes
source_filename: edgebook-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.edgebook.io/integrations/mcp\n- https://edgebook-mcp.alexdubelko.workers.dev/.well-known/oauth-protected-resource\ndocs: https://docs.edgebook.io/integrations/mcp\nscopes:\n- name: edgebook:read\n  description: Read journal entries and trading configuration\n  default: true\n- name: edgebook:write\n  description: Create and update entries\n  default: true\n- name: edgebook:images\n  description: Upload and retrieve chart images\n  default: true\n- name: edgebook:archive\n  description: Archive trades. Must be requested explicitly and approved separately\n  default: false\nnote: A client that requests no specific scopes gets read, write, and image access. Archive access is never granted by default.\n"
source_yaml_url: https://artifacts.apis.io/edgebook-io/scopes/edgebook-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Trading Journal
- Trading
- Fintech
- MCP
- AI Agents
- OAuth
token_bound: false
token_urls: []
---
