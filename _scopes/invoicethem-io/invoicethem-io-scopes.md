---
authorization_urls: []
description: ''
docs: https://invoicethem.io/agents
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: InvoiceThem Scopes
name_suffix: OAuth Scopes
note: The OAuth scopes are generic OIDC scopes; product permissions are chosen as a consent level (OAuth) or per permission (API key), as documented on the agents page.
oauth_evidence: true
overview: 'InvoiceThem publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the InvoiceThem API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: InvoiceThem
provider_slug: invoicethem-io
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (scopes_supported in the protected resource metadata).
  flows: []
  scope: openid
- description: Basic profile claims.
  flows: []
  scope: profile
- description: Email claim.
  flows: []
  scope: email
- description: Refresh tokens.
  flows: []
  scope: offline_access
slug: invoicethem-io-scopes
source_filename: invoicethem-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://api.invoicethem.io/.well-known/oauth-protected-resource\n- https://invoicethem.io/agents\ndocs: https://invoicethem.io/agents\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported in the protected resource metadata).\n- name: profile\n  description: Basic profile claims.\n- name: email\n  description: Email claim.\n- name: offline_access\n  description: Refresh tokens.\npermission_levels:\n- name: Read only\n  description: See invoices, clients, totals and your plan.\n- name: Read and draft\n  description: Also create and edit draft invoices, add and edit clients, edit company details; email an invoice\n    to a client only after the user says yes; get a Pro checkout link (user pays in the browser).\nnote: The OAuth scopes are generic OIDC scopes; product permissions are chosen as a consent level\n  (OAuth) or per permission (API key), as documented on the agents page.\n"
source_yaml_url: https://artifacts.apis.io/invoicethem-io/scopes/invoicethem-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Invoicing
- Freelancers
- Billing
- Accounting
- MCP
- AI Agents
token_bound: false
token_urls: []
---
