---
authorization_urls: []
description: ''
docs: https://support.dripos.com/integrations/dripos-mcp-privacy
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Dripos Scopes
name_suffix: OAuth Scopes
note: Scopes advertised by the Dripos MCP connector's OAuth discovery documents (protected-resource metadata lists reports:read; authorization-server metadata lists reports:read and offline_access). The docs do not publish a scope reference page; descriptions are from the connector docs.
oauth_evidence: true
overview: 'Dripos publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dripos API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dripos
provider_slug: dripos
schemes: []
scope_count: 2
scope_names:
- reports:read
- offline_access
scopes:
- description: Read-only access to Dripos report data (locations, sales summary, product sales, modifier sales, labor vs sales) for the company selected at sign-in.
  flows: []
  scope: reports:read
- description: Refresh grant; a connection lasts until you disconnect, or 7 days idle, or 30 days total, whichever comes first.
  flows: []
  scope: offline_access
slug: dripos-scopes
source_filename: dripos-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: https://auth.dripos.com/.well-known/oauth-authorization-server\ndocs: https://support.dripos.com/integrations/dripos-mcp-privacy\nname: Dripos OAuth scopes\nnote: Scopes advertised by the Dripos MCP connector's OAuth discovery documents (protected-resource metadata lists reports:read; authorization-server metadata lists reports:read and offline_access). The docs do not publish a scope reference page; descriptions are from the connector docs.\nscopes:\n- name: reports:read\n  description: Read-only access to Dripos report data (locations, sales summary, product sales, modifier sales, labor vs sales) for the company selected at sign-in.\n  source: https://mcp.dripos.com/.well-known/oauth-protected-resource\n- name: offline_access\n  description: Refresh grant; a connection lasts until you disconnect, or 7 days idle, or 30 days total, whichever comes first.\n  source: https://auth.dripos.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/dripos/scopes/dripos-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Point of Sale
- Coffee Shops
- Restaurants
- Online Ordering
- Kitchen Display System
- Hospitality
- Payments
token_bound: false
token_urls: []
---
