---
authorization_urls: []
description: ''
docs: https://skimguard.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: SkimGuard Scopes
name_suffix: OAuth Scopes
note: scopes_supported is identical in the protected-resource metadata and https://auth.skimguard.io/.well-known/oauth-authorization-server (both HTTP 200). Descriptions are from the MCP docs tier table; the docs do not print the scope strings themselves.
oauth_evidence: true
overview: 'SkimGuard publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the SkimGuard API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SkimGuard
provider_slug: skimguard-io
schemes: []
scope_count: 3
scope_names:
- skimguard:business
- skimguard:partner
- skimguard:licensee
scopes:
- description: Business tier tools -- skimguard_my_locations, skimguard_my_stale_locations, skimguard_my_scanner_health, skimguard_location_devices (own locations only).
  flows: []
  scope: skimguard:business
- description: Partner tier tools -- skimguard_my_merchants, skimguard_my_earnings (own partner account only).
  flows: []
  scope: skimguard:partner
- description: Data Licensee tier tools -- aggregate regional risk and device prevalence trends; also gets Business and Partner tools for its own IDs.
  flows: []
  scope: skimguard:licensee
slug: skimguard-io-scopes
source_filename: skimguard-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: https://mcp.skimguard.io/.well-known/oauth-protected-resource\ndocs: https://skimguard.io/mcp/\nnote: scopes_supported is identical in the protected-resource metadata and https://auth.skimguard.io/.well-known/oauth-authorization-server (both HTTP 200). Descriptions are from the MCP docs tier table; the docs do not print the scope strings themselves.\nscopes:\n- name: skimguard:business\n  description: Business tier tools -- skimguard_my_locations, skimguard_my_stale_locations, skimguard_my_scanner_health, skimguard_location_devices (own locations only).\n- name: skimguard:partner\n  description: Partner tier tools -- skimguard_my_merchants, skimguard_my_earnings (own partner account only).\n- name: skimguard:licensee\n  description: Data Licensee tier tools -- aggregate regional risk and device prevalence trends; also gets Business and Partner tools for its own IDs.\n"
source_yaml_url: https://artifacts.apis.io/skimguard-io/scopes/skimguard-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Payment Security
- Fraud Prevention
- Card Skimming
- Retail
- PCI DSS
- MCP
- Mobile App
token_bound: false
token_urls: []
---
