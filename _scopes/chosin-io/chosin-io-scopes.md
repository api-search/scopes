---
authorization_urls: []
description: ''
docs: https://api.chosin.io/mcp/payments/skill.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Chosin Scopes
name_suffix: OAuth Scopes
note: Scope descriptions are not published; the mapping shown is the manifest tool family that carries the same name.
oauth_evidence: true
overview: 'Chosin publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Chosin API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Chosin
provider_slug: chosin-io
schemes: []
scope_count: 5
scope_names:
- wallet
- payment
- mandate
- verdict
- trust
scopes:
- description: Covers the wallet-family tools in the payments MCP manifest (get_wallet, list_transactions, request_funding)
  flows: []
  scope: wallet
- description: Covers the payment-family tools in the payments MCP manifest (accept_delivery, accept_fee_consent, accept_marketplace_order, accept_seller_agreement, accept_transfer, attest_marketplace_delivery, authorize_payment, boardroom_execute, cancel_authorization, create_charge, create_listing, dispute_marketplace_order, get_charge, get_fee_consent, get_marketplace_ord)
  flows: []
  scope: payment
- description: Covers the mandate-family tools in the payments MCP manifest (check_mandate, get_mandate_summary, request_mandate_change)
  flows: []
  scope: mandate
- description: Covers the verdict-family tools in the payments MCP manifest (get_session_state, get_verdict)
  flows: []
  scope: verdict
- description: Covers the trust-family tools in the payments MCP manifest (await_platform_message, boardroom_acknowledge, boardroom_get_evidence, boardroom_get_messages, boardroom_get_task, boardroom_handoff, boardroom_post_message, boardroom_propose_action, boardroom_report_delivery, get_agent_card, get_decision_trail, get_dispute, get_errand_checklist, get_errand_report,)
  flows: []
  scope: trust
slug: chosin-io-scopes
source_filename: chosin-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.chosin.io/.well-known/oauth-protected-resource (scopes_supported); tool families from https://api.chosin.io/mcp/payments/manifest\nscopes:\n- name: wallet\n  description: Covers the wallet-family tools in the payments MCP manifest (get_wallet, list_transactions, request_funding)\n- name: payment\n  description: Covers the payment-family tools in the payments MCP manifest (accept_delivery, accept_fee_consent,\n    accept_marketplace_order, accept_seller_agreement, accept_transfer, attest_marketplace_delivery, authorize_payment,\n    boardroom_execute, cancel_authorization, create_charge, create_listing, dispute_marketplace_order, get_charge,\n    get_fee_consent, get_marketplace_ord)\n- name: mandate\n  description: Covers the mandate-family tools in the payments MCP manifest (check_mandate, get_mandate_summary,\n    request_mandate_change)\n- name: verdict\n  description: Covers the verdict-family tools in the payments\
  \ MCP manifest (get_session_state, get_verdict)\n- name: trust\n  description: Covers the trust-family tools in the payments MCP manifest (await_platform_message, boardroom_acknowledge,\n    boardroom_get_evidence, boardroom_get_messages, boardroom_get_task, boardroom_handoff, boardroom_post_message,\n    boardroom_propose_action, boardroom_report_delivery, get_agent_card, get_decision_trail, get_dispute, get_errand_checklist,\n    get_errand_report,)\nnote: Scope descriptions are not published; the mapping shown is the manifest tool family that carries the same\n  name.\ndocs: https://api.chosin.io/mcp/payments/skill.md\n"
source_yaml_url: https://artifacts.apis.io/chosin-io/scopes/chosin-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Payments
- AI Agents
- Agentic Commerce
- MCP
- Identity
- Stablecoins
- Authorization
token_bound: false
token_urls: []
---
