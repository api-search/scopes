---
authorization_urls: []
description: ''
docs: https://zestli.ai/assistant-permissions
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Zestli Scopes
name_suffix: OAuth Scopes
note: Scopes from the live OAuth protected-resource metadata; tool-to-scope mapping from each tool _meta.securitySchemes in the saved tools/list; descriptions from the security and assistant-permissions pages.
oauth_evidence: true
overview: 'Zestli publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Zestli API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Zestli
provider_slug: zestli-ai
schemes: []
scope_count: 6
scope_names:
- commerce:search
- commerce:manage
- commerce:book
- commerce:account
- commerce:business
- commerce:creator
scopes:
- description: ''
  flows: []
  scope: commerce:search
- description: Read account and booking state (e.g. get_account, get_booking_status, get_split_payment per the security page).
  flows: []
  scope: commerce:manage
- description: Quote, prepare, confirm, change and cancel bookings; tools that can move money (charge or refund) carry this scope.
  flows: []
  scope: commerce:book
- description: ''
  flows: []
  scope: commerce:account
- description: Separate opt-in permission for operator tools (business_*); requires an active role on a business.
  flows: []
  scope: commerce:business
- description: Creator tools (creator_*).
  flows: []
  scope: commerce:creator
slug: zestli-ai-scopes
source_filename: zestli-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.zestli.ai/.well-known/oauth-protected-resource\ndocs: https://zestli.ai/assistant-permissions\nnote: Scopes from the live OAuth protected-resource metadata; tool-to-scope mapping from each tool _meta.securitySchemes\n  in the saved tools/list; descriptions from the security and assistant-permissions pages.\nauthorization_server: https://api.zestli.ai/commerce\nscopes:\n- name: commerce:search\n  tools: []\n  note: Advertised in scopes_supported; no tool in the live tools/list declares it.\n- name: commerce:manage\n  tools:\n  - get_account\n  - get_booking_status\n  - get_split_payment\n  - list_date_change_options\n  - list_my_bookings\n  description: Read account and booking state (e.g. get_account, get_booking_status, get_split_payment per the security\n    page).\n- name: commerce:book\n  tools:\n  - answer_package_part_cancellation\n  - ask_someone_to_pay\n  - booking_support\n  - cancel_booking\n  - cancel_split_payment\n\
  \  - change_guests\n  - confirm_booking\n  - manage_account\n  - manage_receipts\n  - open_saved_card_setup\n  - prepare_booking\n  - quote\n  - request_date_change\n  - request_human_booking_approval\n  - request_offering\n  - respond_to_damage\n  - send_feedback\n  - start_split_payment\n  - tell_operator\n  - update_split_share\n  description: Quote, prepare, confirm, change and cancel bookings; tools that can move money (charge or refund)\n    carry this scope.\n- name: commerce:account\n  tools:\n  - disconnect_assistant\n  - manage_account\n  - manage_receipts\n- name: commerce:business\n  tools:\n  - business_apply_source_change\n  - business_bring_over_claimed_listing\n  - business_cancel\n  - business_create_calendar_feed\n  - business_decide_booking_request\n  - business_decide_goodwill_refund\n  - business_edit_offering\n  - business_get_availability\n  - business_get_condition_record\n  - business_get_money\n  - business_get_offering_records\n  - business_get_operating_brief\n\
  \  - business_get_operator_tax_period\n  - business_get_operator_terms\n  - business_get_partners\n  - business_get_records\n  - business_get_rooms\n  - business_get_setup_progress\n  - business_get_source\n  - business_list_bookings\n  - business_list_changes\n  - business_list_goodwill_refunds\n  - business_list_media\n  - business_list_notices\n  - business_list_offerings\n  - business_list_reviews\n  - business_list_team\n  - business_list_weather_cancellations\n  - business_manage_automation\n  - business_manage_media\n  - business_manage_sources\n  - business_mark_notices_read\n  - business_partners\n  - business_plan_package\n  - business_preview_cancellation\n  - business_read_offering\n  - business_remove\n  - business_respond\n  - business_save_business\n  - business_set_availability\n  - business_start_payouts\n  - business_take_payment\n  - business_update_booking\n  description: Separate opt-in permission for operator tools (business_*); requires an active role on a business.\n\
  - name: commerce:creator\n  tools:\n  - creator_disconnect_assistant\n  - creator_find_local_businesses\n  - creator_get_creator_status\n  - creator_get_money\n  - creator_get_records\n  - creator_invite_business_owner\n  - creator_list_my_businesses\n  - creator_work\n  description: Creator tools (creator_*).\nno_auth_tools:\n- check_availability\n- get_supply_details\n- search_supply\n"
source_yaml_url: https://artifacts.apis.io/zestli-ai/scopes/zestli-ai-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Travel
- Booking
- Hospitality
- Tours And Activities
- MCP
- AI Agents
- Commerce
token_bound: false
token_urls: []
---
