---
authorization_urls: []
description: ''
docs: https://linklane.ai/ai
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: LinkLane Scopes
name_suffix: OAuth Scopes
note: scopes_supported from RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata (both HTTP 200, 2026-12-23). Tool-to-scope mapping is read from each tool's _meta.securitySchemes in the saved tools/list (json-schema/linklane-mcp-tools-list.json). The docs publish no scope reference page; descriptions are derived from the tools that require each scope.
oauth_evidence: true
overview: 'LinkLane publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LinkLane API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LinkLane
provider_slug: linklane
schemes: []
scope_count: 5
scope_names:
- quotes:read
- shipments:read
- bookings:write
- account:read
- account:write
scopes:
- description: Quotes and quote lookup at the connected account's own prices (anonymous access also allowed).
  flows: []
  scope: quotes:read
- description: The connected shipper's shipments, live tracking and documents (BOL, POD, invoice).
  flows: []
  scope: shipments:read
- description: Review and confirm a booking of a held quote option.
  flows: []
  scope: bookings:write
- description: Claims, standing orders, saved docks, team and freight spend.
  flows: []
  scope: account:read
- description: Pause/resume/skip standing orders, save or remove docks, invite teammates.
  flows: []
  scope: account:write
slug: linklane-scopes
source_filename: linklane-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: https://mcp.linklane.ai/.well-known/oauth-protected-resource\ndocs: https://linklane.ai/ai\nnote: >-\n  scopes_supported from RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata\n  (both HTTP 200, 2026-12-23). Tool-to-scope mapping is read from each tool's _meta.securitySchemes in\n  the saved tools/list (json-schema/linklane-mcp-tools-list.json). The docs publish no scope reference\n  page; descriptions are derived from the tools that require each scope.\nscopes:\n- name: quotes:read\n  description: Quotes and quote lookup at the connected account's own prices (anonymous access also allowed).\n  tools: [get_freight_quote, get_quote_by_id]\n- name: shipments:read\n  description: The connected shipper's shipments, live tracking and documents (BOL, POD, invoice).\n  tools: [list_my_shipments, track_shipment, get_shipment_documents]\n- name: bookings:write\n  description: Review and confirm a booking\
  \ of a held quote option.\n  tools: [prepare_booking, confirm_booking]\n- name: account:read\n  description: Claims, standing orders, saved docks, team and freight spend.\n  tools: [list_my_claims, list_standing_orders, list_saved_docks, list_team, get_spend_summary]\n- name: account:write\n  description: Pause/resume/skip standing orders, save or remove docks, invite teammates.\n  tools: [change_standing_order, save_dock, remove_saved_dock, invite_teammate, confirm_invite]\n"
source_yaml_url: https://artifacts.apis.io/linklane/scopes/linklane-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Freight
- Freight Brokerage
- Logistics
- Shipping
- Trucking
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
