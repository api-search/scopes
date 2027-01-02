---
api_specs:
- filename: orange-slice-openapi-generated.yml
  format: yaml
  label: Orange Slice API
  slug: orange-slice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orange-slice/openapi/_ae-authored/orange-slice-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://www.orangeslice.ai/security
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Orange Slice Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Orange Slice publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Orange Slice API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Orange Slice
provider_slug: orange-slice
schemes: []
scope_count: 4
scope_names:
- mcp
- enrich
- read
- send
scopes:
- description: OAuth scope for the remote MCP server (scopes_supported in the authorization-server and protected-resource metadata).
  flows: []
  scope: mcp
- description: Key scope required by enrichment, search and AI capabilities (stated on each capability skill.md).
  flows: []
  scope: enrich
- description: 'Key scope for read-only vendor operations: instantly.accounts, instantly.campaigns, peopledatalabs.personEnrich, unipile.resolveProfile, unipile.sentInvitations.'
  flows: []
  scope: read
- description: 'Key scope for outreach: instantly.addLead, unipile.invite, unipile.message, unipile.withdrawInvite.'
  flows: []
  scope: send
slug: orange-slice-scopes
source_filename: orange-slice-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://www.orangeslice.ai/.well-known/oauth-authorization-server\n- https://www.orangeslice.ai/llms.txt\ndocs: https://www.orangeslice.ai/security\nscopes:\n- name: mcp\n  kind: oauth\n  description: OAuth scope for the remote MCP server (scopes_supported in the authorization-server and protected-resource\n    metadata).\n- name: enrich\n  kind: api-key\n  description: Key scope required by enrichment, search and AI capabilities (stated on each capability skill.md).\n- name: read\n  kind: api-key\n  description: 'Key scope for read-only vendor operations: instantly.accounts, instantly.campaigns, peopledatalabs.personEnrich,\n    unipile.resolveProfile, unipile.sentInvitations.'\n- name: send\n  kind: api-key\n  description: 'Key scope for outreach: instantly.addLead, unipile.invite, unipile.message, unipile.withdrawInvite.'\n"
source_yaml_url: https://artifacts.apis.io/orange-slice/scopes/orange-slice-scopes.yml
summary_line: 4 scopes
tags:
- Company
- B2B Data
- Lead Enrichment
- Sales Prospecting
- Sales Intelligence
- AI Agents
- MCP
- CLI
token_bound: false
token_urls: []
---
