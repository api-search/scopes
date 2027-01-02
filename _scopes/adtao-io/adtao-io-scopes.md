---
authorization_urls: []
description: ''
docs: https://adtao.io/mcp/access
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AdTAO Scopes
name_suffix: OAuth Scopes
note: scopes_supported read/write served by both the protected-resource and authorization-server metadata on mcp.adtao.io; descriptions from the access and quickstart docs.
oauth_evidence: true
overview: 'AdTAO publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AdTAO API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AdTAO
provider_slug: adtao-io
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: Read connected Google Ads accounts and AdTAO data (read-only connection).
  flows: []
  scope: read
- description: Propose (stage) changes for human approval; the sign-in option "Let your AI app propose changes for your approval".
  flows: []
  scope: write
slug: adtao-io-scopes
source_filename: adtao-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: AdTAO OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://mcp.adtao.io/.well-known/oauth-protected-resource\ndocs: https://adtao.io/mcp/access\nscopes:\n- name: read\n  description: Read connected Google Ads accounts and AdTAO data (read-only connection).\n- name: write\n  description: Propose (stage) changes for human approval; the sign-in option \"Let your AI app propose changes for your approval\".\nnote: scopes_supported read/write served by both the protected-resource and authorization-server metadata on mcp.adtao.io; descriptions from the\n  access and quickstart docs.\n"
source_yaml_url: https://artifacts.apis.io/adtao-io/scopes/adtao-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Advertising
- Google Ads
- PPC
- MCP
- AI Agents
- Marketing
token_bound: false
token_urls: []
---
