---
authorization_urls: []
description: ''
docs: https://docs.farel.io/distribution-api.html#_scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Farel Scopes
name_suffix: OAuth Scopes
note: Scopes are carried in the Distribution API session token (a JWT minted by an HMAC-signed call), not issued through an OAuth 2.0 authorization server. The token is granted the intersection of requested and entitled scopes; an empty or absent list grants every entitled scope; a missing scope returns 403 SCOPE_INSUFFICIENT. Ping needs no scope.
oauth_evidence: true
overview: 'Farel publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Farel API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Farel
provider_slug: farel
schemes: []
scope_count: 9
scope_names:
- search:read
- fare:read
- order:write
- order:read
- ancillary:read
- ancillary:write
- assistance:read
- assistance:write
- wallet:read
scopes:
- description: Flight search, the flight calendar and routes, the flight ancillary catalog and seat map, the special assistance catalog and the booking rules
  flows: []
  scope: search:read
- description: Offer re-pricing and the per-passenger price breakdown
  flows: []
  scope: fare:read
- description: Seat holds, order creation, wallet payment of the order, refunds, exchanges (commit, settlement, cancellation), infant additions (addition, settlement, cancellation) and online check-in
  flows: []
  scope: order:write
- description: Reading order details, tickets, the refund quote, the exchange quote, the online check-in state and boarding passes
  flows: []
  scope: order:read
- description: Listing available and selected ancillaries for an order
  flows: []
  scope: ancillary:read
- description: Buying ancillaries and selecting seats for a paid order, and settling or cancelling that addition
  flows: []
  scope: ancillary:write
- description: Listing available and selected special assistance (SSR) for an order
  flows: []
  scope: assistance:read
- description: Adding special assistance (SSR) to an order
  flows: []
  scope: assistance:write
- description: Reading the partner wallet balance and transaction statement
  flows: []
  scope: wallet:read
slug: farel-scopes
source_filename: farel-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.farel.io/distribution-api.html#_scopes\ndocs: https://docs.farel.io/distribution-api.html#_scopes\nname: Farel Distribution API scopes\nnote: Scopes are carried in the Distribution API session token (a JWT minted by an HMAC-signed call), not issued through an OAuth 2.0 authorization server. The token is granted the intersection of requested and entitled scopes; an empty or absent list grants every entitled scope; a missing scope returns 403 SCOPE_INSUFFICIENT. Ping needs no scope.\nscopes:\n- name: search:read\n  description: Flight search, the flight calendar and routes, the flight ancillary catalog and seat map, the special assistance catalog and the booking rules\n- name: fare:read\n  description: Offer re-pricing and the per-passenger price breakdown\n- name: order:write\n  description: Seat holds, order creation, wallet payment of the order, refunds, exchanges (commit, settlement, cancellation), infant additions\
  \ (addition, settlement, cancellation) and online check-in\n- name: order:read\n  description: Reading order details, tickets, the refund quote, the exchange quote, the online check-in state and boarding passes\n- name: ancillary:read\n  description: Listing available and selected ancillaries for an order\n- name: ancillary:write\n  description: Buying ancillaries and selecting seats for a paid order, and settling or cancelling that addition\n- name: assistance:read\n  description: Listing available and selected special assistance (SSR) for an order\n- name: assistance:write\n  description: Adding special assistance (SSR) to an order\n- name: wallet:read\n  description: Reading the partner wallet balance and transaction statement\n"
source_yaml_url: https://artifacts.apis.io/farel/scopes/farel-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Airlines
- Aviation
- Passenger Service System
- Reservations
- Travel
- Check-In
- Distribution
- Payments
token_bound: false
token_urls: []
---
