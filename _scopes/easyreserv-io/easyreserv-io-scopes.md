---
authorization_urls: []
description: ''
docs: https://easyreserv.io/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: EasyReserv Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'EasyReserv publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EasyReserv API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EasyReserv
provider_slug: easyreserv-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- b2c:book
scopes:
- description: Read-only access to a location's EasyOS data (sales, bookings, stock, suppliers, timesheets, Z reports) through the ERP MCP connector.
  flows: []
  scope: mcp:read
- description: 'Account-bound booking tools: book_reservation, my_reservations, cancel_reservation.'
  flows: []
  scope: b2c:book
slug: easyreserv-io-scopes
source_filename: easyreserv-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api.easyreserv.io/.well-known/oauth-authorization-server (scopes_supported); https://api.easyreserv.io/.well-known/oauth-protected-resource; https://api.easyreserv.io/.well-known/oauth-protected-resource/b2c/mcp\ndocs: https://easyreserv.io/llms.txt\nname: EasyReserv OAuth scopes\nscopes:\n- scope: mcp:read\n  resource: https://api.easyreserv.io/mcp\n  description: Read-only access to a location's EasyOS data (sales, bookings, stock, suppliers, timesheets, Z reports) through the ERP MCP connector.\n  source: https://api.easyreserv.io/.well-known/oauth-protected-resource\n- scope: b2c:book\n  resource: https://api.easyreserv.io/b2c/mcp\n  description: 'Account-bound booking tools: book_reservation, my_reservations, cancel_reservation.'\n  source: https://api.easyreserv.io/.well-known/oauth-protected-resource/b2c/mcp\n"
source_yaml_url: https://artifacts.apis.io/easyreserv-io/scopes/easyreserv-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Reservations
- Booking
- Restaurant
- Hospitality
- MCP
- ERP
- Point-of-Sale
- Moldova
token_bound: false
token_urls: []
---
