---
authorization_urls: []
description: ''
docs: https://kexlo.io/ai-assistants#client-accounts
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Kexlo Scopes
name_suffix: OAuth Scopes
note: The docs describe consent categories chosen at OAuth sign-in for the client MCP connector; they do not publish scope identifier strings. Names below are the docs' category labels, not wire-level scope values.
oauth_evidence: true
overview: 'Kexlo publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kexlo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kexlo
provider_slug: kexlo-io
schemes: []
scope_count: 4
scope_names:
- Read
- Orders
- Products and stock
- Settings
scopes:
- description: Always granted. "Store briefing, orders, shipments and delivery problems, products, stock and restock suggestions, credit and spending, shipping prices, order profit, profit and loss, ad results, chargebacks and settings."
  flows: []
  scope: Read
- description: Optional ("you allow it"). "Create, fulfill and reship orders, correct a delivery address, sync orders from Shopify and recheck problem orders. Shipping uses your prepaid Kexlo credit."
  flows: []
  scope: Orders
- description: Optional. "Add and edit products, link SKUs, record received units and set low-stock alerts."
  flows: []
  scope: Products and stock
- description: Optional. "Autopilot Fulfillment rules, the 12-hour buffer, hidden orders and the weekly inventory email."
  flows: []
  scope: Settings
slug: kexlo-io-scopes
source_filename: kexlo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Kexlo OAuth permissions\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://kexlo.io/ai-assistants.md\ndocs: https://kexlo.io/ai-assistants#client-accounts\nnote: The docs describe consent categories chosen at OAuth sign-in for the client MCP connector; they do not publish scope identifier strings. Names below are the docs' category labels, not wire-level scope values.\nscopes:\n- name: Read\n  description: 'Always granted. \"Store briefing, orders, shipments and delivery problems, products, stock and restock suggestions, credit and spending, shipping prices, order profit, profit and loss, ad results, chargebacks and settings.\"'\n- name: Orders\n  description: 'Optional (\"you allow it\"). \"Create, fulfill and reship orders, correct a delivery address, sync orders from Shopify and recheck problem orders. Shipping uses your prepaid Kexlo credit.\"'\n- name: Products and stock\n  description: 'Optional. \"Add and edit products, link SKUs, record received units\
  \ and set low-stock alerts.\"'\n- name: Settings\n  description: 'Optional. \"Autopilot Fulfillment rules, the 12-hour buffer, hidden orders and the weekly inventory email.\"'\n"
source_yaml_url: https://artifacts.apis.io/kexlo-io/scopes/kexlo-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Shipping
- Fulfillment
- Sourcing
- Logistics
- E-Commerce
- DDP
- China
- MCP
token_bound: false
token_urls: []
---
