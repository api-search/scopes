---
api_specs:
- filename: rever-catalog-api-openapi.yml
  format: yaml
  label: REVER Catalog API
  slug: rever-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-catalog-api-openapi.yml
- filename: rever-exchanges-api-openapi.yml
  format: yaml
  label: REVER Exchanges API
  slug: rever-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-exchanges-api-openapi.yml
- filename: rever-logistics-api-openapi.yml
  format: yaml
  label: REVER Logistics API
  slug: rever-logistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-logistics-api-openapi.yml
- filename: rever-orders-api-openapi.yml
  format: yaml
  label: REVER Orders API
  slug: rever-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-orders-api-openapi.yml
- filename: rever-processes-api-openapi.yml
  format: yaml
  label: REVER Processes API
  slug: rever-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-processes-api-openapi.yml
- filename: rever-return-reasons-api-openapi.yml
  format: yaml
  label: REVER Return Reasons API
  slug: rever-return-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-return-reasons-api-openapi.yml
- filename: rever-settings-api-openapi.yml
  format: yaml
  label: REVER Settings API
  slug: rever-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-settings-api-openapi.yml
- filename: rever-gift-cards-api-openapi.yml
  format: yaml
  label: REVER Gift Cards API
  slug: rever-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-gift-cards-api-openapi.yml
- filename: rever-promo-codes-api-openapi.yml
  format: yaml
  label: REVER Promo Codes API
  slug: rever-promo-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rever/openapi/rever-promo-codes-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.itsrever.com/guides/api-key-scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: REVER Scopes
name_suffix: OAuth Scopes
note: 'These are API-key scopes chosen when a key is created in the REVER dashboard (Account -> Integrations -> API keys), not OAuth 2.0 scopes. Keys created before scopes existed have full access. A call outside a key''s scopes is refused with 403 Forbidden and a message naming the missing scope (e.g. "missing scope: process:comment"). Scopes cannot be edited; create a new key instead. The endpoint lists name many paths absent from the public Admin API bundle.'
oauth_evidence: true
overview: 'REVER publishes 23 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the REVER API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: REVER
provider_slug: rever
schemes: []
scope_count: 23
scope_names:
- process:read
- process:create
- process:comment
- process:request_photos
- process:authorize
- process:review
- process:restock
- process:change_refund_method
- process:transactions
- process:mark_as_refunded
- process:update_status
- process:cancel
- process:update
- logistics:read
- logistics:create
- logistics:update_shipping_status
- logistics:change_carrier
- logistics:set_store_address
- analytics:read
- settings:read
- settings:write
- credentials:read
- credentials:write
scopes:
- description: 'See returns: details, summaries, lists and exports, their transactions, reviews, documents and restocks, and the previews to check before changing a refund method or cancelling an exchange.'
  flows: []
  scope: process:read
- description: Create returns through the API.
  flows: []
  scope: process:create
- description: Add a comment to a return.
  flows: []
  scope: process:comment
- description: Send the customer an email asking for more photos of the returned items.
  flows: []
  scope: process:request_photos
- description: Approve or reject a return that is waiting for your authorization, and optionally change the refund amount.
  flows: []
  scope: process:authorize
- description: 'Send the result of the warehouse review: which units arrived, and whether each is approved, rejected or missing. The review decides the refund.'
  flows: []
  scope: process:review
- description: Put returned items back in stock in your store.
  flows: []
  scope: process:restock
- description: Change how an existing return is refunded, for example from the original payment method to a gift card.
  flows: []
  scope: process:change_refund_method
- description: Add transactions and adjustments to a return.
  flows: []
  scope: process:transactions
- description: Tell REVER that your store refunded the customer itself.
  flows: []
  scope: process:mark_as_refunded
- description: Move a return to another workflow status.
  flows: []
  scope: process:update_status
- description: Cancel a return. It cannot be undone.
  flows: []
  scope: process:cancel
- description: 'Change any field of a return in one call, including the customer''s address. This is the broadest access to returns: give it only to an integration you fully trust.'
  flows: []
  scope: process:update
- description: See logistics orders, pickups and labels, and check whether a pickup is available.
  flows: []
  scope: logistics:read
- description: Create logistics orders and pickups, and register orders created outside REVER.
  flows: []
  scope: logistics:create
- description: Set the shipping status of a return, for example when your carrier reports it in transit or delivered. `transition_lkss` applies only valid moves; `update_lkss` writes any status.
  flows: []
  scope: logistics:update_shipping_status
- description: Change the provider and carrier a return ships with.
  flows: []
  scope: logistics:change_carrier
- description: Set the store address of an in-store return.
  flows: []
  scope: logistics:set_store_address
- description: Return rates, reports, sizing insights and the analytics assistant.
  flows: []
  scope: analytics:read
- description: Return and exchange conditions, branding, warehouses, workflows, contacts and copies.
  flows: []
  scope: settings:read
- description: Change that configuration.
  flows: []
  scope: settings:write
- description: Your platform and carrier credentials, partner connections and webhook signing secrets.
  flows: []
  scope: credentials:read
- description: Change them, or connect a platform.
  flows: []
  scope: credentials:write
slug: rever-scopes
source_filename: rever-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: REVER API key scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://docs.itsrever.com/guides/api-key-scopes.md\ndocs: https://docs.itsrever.com/guides/api-key-scopes\nnote: 'These are API-key scopes chosen when a key is created in the REVER dashboard (Account -> Integrations -> API keys), not OAuth 2.0 scopes. Keys created before scopes existed have full access. A call outside a key''s scopes is refused with 403 Forbidden and a message naming the missing scope (e.g. \"missing scope: process:comment\"). Scopes cannot be edited; create a new key instead. The endpoint lists name many paths absent from the public Admin API bundle.'\nmechanism: api-key\ndenied_status: 403\nscopes:\n- name: process:read\n  title: Read\n  group: Returns\n  description: 'See returns: details, summaries, lists and exports, their transactions, reviews, documents and restocks, and the previews to check before changing a refund method or cancelling an exchange.'\n  endpoints:\n  - GET\
  \ /v1/ecommerce/restock-locations\n  - POST /v1/processes/carriers\n  - POST /v1/processes/countries\n  - GET /v1/processes/ecommerce/{platform_process_id}\n  - POST /v1/processes/export\n  - POST /v1/processes/export-csv\n  - GET /v1/processes/helpdesk/find/{email}/{group}\n  - POST /v1/processes/line_items/return_reasons\n  - POST /v1/processes/list\n  - GET /v1/processes/logistics/summaries\n  - GET /v1/processes/summaries\n  - POST /v1/processes/warehouses\n  - POST /v1/processes/wfp/claims/get-by-return-process-id\n  - GET /v1/processes/{process_id}\n  - GET /v1/processes/{process_id}/authorization_status\n  - GET /v1/processes/{process_id}/cancel-exchange-preview\n  - GET /v1/processes/{process_id}/documents\n  - GET /v1/processes/{process_id}/full\n  - GET /v1/processes/{process_id}/logistics\n  - GET /v1/processes/{process_id}/review\n  - GET /v1/processes/{process_id}/reviews\n  - GET /v1/processes/{process_id}/transactions\n  - GET /v1/restocks/{process_id}\n  - GET /v1/update/returns/{process_id}/available_refund_method_change_options\n\
  \  - GET /v1/update/returns/{process_id}/calculate_update\n- name: process:create\n  title: Create returns\n  group: Returns\n  description: Create returns through the API.\n  endpoints:\n  - POST /v1/inditex/{ecommerce_id}/allocated_timing_id/derive\n  - POST /v1/inditex/{ecommerce_id}/process\n  - POST /v1/inditex/{ecommerce_id}/refund_methods/calculate\n- name: process:comment\n  title: Add comments\n  group: Returns\n  description: Add a comment to a return.\n  endpoints:\n  - POST /v1/processes/{process_id}/comment\n- name: process:request_photos\n  title: Request photos\n  group: Returns\n  description: Send the customer an email asking for more photos of the returned items.\n  endpoints:\n  - POST /v1/processes/{process_id}/request_photos\n- name: process:authorize\n  title: Authorize returns\n  group: Returns\n  description: Approve or reject a return that is waiting for your authorization, and optionally change the refund amount.\n  endpoints:\n  - POST /v1/ops/submit_authorization\n\
  - name: process:review\n  title: Warehouse reviews\n  group: Returns\n  description: 'Send the result of the warehouse review: which units arrived, and whether each is approved, rejected or missing. The review decides the refund.'\n  endpoints:\n  - POST /v1/ops/ecommerce/review\n  - POST /v1/ops/review\n  - POST /v1/ops/review_by_order_sku\n  - POST /v1/processes/{process_id}/approve_all\n  - POST /v1/processes/{process_id}/review\n- name: process:restock\n  title: Restock items\n  group: Returns\n  description: Put returned items back in stock in your store.\n  endpoints:\n  - POST /v1/ops/restock\n- name: process:change_refund_method\n  title: Change refund method\n  group: Returns\n  description: Change how an existing return is refunded, for example from the original payment method to a gift card.\n  endpoints:\n  - POST /v1/update/returns/{process_id}/update\n- name: process:transactions\n  title: Add transactions\n  group: Returns\n  description: Add transactions and adjustments\
  \ to a return.\n  endpoints:\n  - POST /v1/processes/{process_id}/adjustment\n  - POST /v1/processes/{process_id}/transactions\n- name: process:mark_as_refunded\n  title: Mark as refunded\n  group: Returns\n  description: Tell REVER that your store refunded the customer itself.\n  endpoints:\n  - POST /v1/ops/mark_as_refunded_externally\n- name: process:update_status\n  title: Change status\n  group: Returns\n  description: Move a return to another workflow status.\n  endpoints:\n  - POST /v1/processes/{process_id}/worfklow_status\n- name: process:cancel\n  title: Cancel returns\n  group: Returns\n  description: Cancel a return. It cannot be undone.\n  endpoints:\n  - POST /v1/ops/cancel\n  - POST /v1/update/returns/{process_id}/cancel\n- name: process:update\n  title: Edit returns\n  group: Returns\n  description: 'Change any field of a return in one call, including the customer''s address. This is the broadest access to returns: give it only to an integration you fully trust.'\n  endpoints:\n\
  \  - PATCH /v1/processes/{process_id}/patch\n- name: logistics:read\n  title: Read\n  group: Logistics\n  description: See logistics orders, pickups and labels, and check whether a pickup is available.\n  endpoints:\n  - GET /v1/logistics/orders/{order_id}\n  - POST /v1/logistics/pickup/available\n  - GET /v1/logistics/process-info/{process_id}\n  - GET /v1/logistics/{process_id}/presigned_url_label\n- name: logistics:create\n  title: Create shipments and pickups\n  group: Logistics\n  description: Create logistics orders and pickups, and register orders created outside REVER.\n  endpoints:\n  - POST /v1/logistics/orders\n  - PUT /v1/logistics/orders\n  - POST /v1/logistics/pickup\n- name: logistics:update_shipping_status\n  title: Update shipping status\n  group: Logistics\n  description: Set the shipping status of a return, for example when your carrier reports it in transit or delivered. `transition_lkss` applies only valid moves; `update_lkss` writes any status.\n  endpoints:\n  -\
  \ POST /v1/ops/transition_lkss\n  - POST /v1/ops/update_lkss\n- name: logistics:change_carrier\n  title: Change carrier\n  group: Logistics\n  description: Change the provider and carrier a return ships with.\n  endpoints:\n  - POST /v1/processes/{process_id}/logistics\n- name: logistics:set_store_address\n  title: Set store address\n  group: Logistics\n  description: Set the store address of an in-store return.\n  endpoints:\n  - POST /v1/processes/{process_id}/store_address\n- name: analytics:read\n  title: Read\n  group: Analytics\n  description: Return rates, reports, sizing insights and the analytics assistant.\n  endpoints:\n  - POST /v1/analytics/classify_free_text_ticket\n  - GET /v1/analytics/dashboard_referrals/{ecommerce_group}\n  - POST /v1/analytics/ecommerce/{ecommerce_id}/chat\n  - GET /v1/analytics/get_ai_insights\n  - GET /v1/analytics/invoicing_copies\n  - GET /v1/analytics/invoicing_info_by_stripe_customer\n  - GET /v1/analytics/reports\n  - GET /v1/analytics/scope/portals\n\
  \  - GET /v1/analytics/sizing/cycle/{store_id}\n  - GET /v1/analytics/sizing/cycles/{store_id}\n  - GET /v1/analytics/sizing/models/{store_id}\n  - GET /v1/analytics/sizing/models/{store_id}/{model_key}\n  - GET /v1/analytics/sizing/overview/{store_id}\n  - GET /v1/analytics/wrongly_sized_products/tab/{store_id}\n  - GET /v1/analytics/{ecommerce_id}/available_filters\n  - GET /v1/analytics/{ecommerce_id}/invoicing_info\n  - GET /v1/analytics/{ecommerce_id}/period_return_rate\n  - GET /v1/analytics/{ecommerce_id}/problematic_products\n  - GET /v1/analytics/{ecommerce_id}/product_analytics/detail_view\n  - GET /v1/analytics/{ecommerce_id}/products\n  - GET /v1/analytics/{ecommerce_id}/products/main_view\n  - GET /v1/analytics/{ecommerce_id}/products/{product_id}/return_rate\n  - GET /v1/analytics/{ecommerce_id}/products/{product_id}/return_rate/countries\n  - GET /v1/analytics/{ecommerce_id}/return_rate_table\n  - GET /v1/analytics/{ecommerce_id}/return_rate_table/countries\n  - GET /v1/analytics/{ecommerce_id}/returns_analytics/main_view\n\
  \  - GET /v1/analytics/{ecommerce_id}/returns_analytics/returns_by_country\n  - GET /v1/analytics/{ecommerce_id}/returns_analytics/types_by_day\n  - GET /v1/analytics/{ecommerce_id}/returns_analytics/upsell\n  - GET /v1/analytics/{store_id}/products/{product_id}/return_rate/store_level\n  - GET /v1/analytics/{store_id}/products/{product_id}/returns_by_country\n- name: settings:read\n  title: Read\n  group: Store settings\n  description: Return and exchange conditions, branding, warehouses, workflows, contacts and copies.\n  endpoints:\n  - GET /v1/analytics/integrations\n  - GET /v1/analytics/integrations/status\n  - GET /v1/analytics/integrations/{integration_name}/details\n  - GET /v1/businessrules/ecommerce/{ecommerce_id}/returnamount\n  - GET /v1/businessrules/ecommerce/{ecommerce_id}/returnamount-available\n  - GET /v1/configs/branding/{ecommerce_id}\n  - GET /v1/configs/contacts/{ecommerce_id}\n  - GET /v1/configs/ecommerce/{ecommerce_id}\n  - GET /v1/configs/ecommerces/{ecommerce_id}/dynamicwarehouse\n\
  \  - GET /v1/configs/ecommerces/{ecommerce_id}/warehouses\n  - GET /v1/configs/ecommerces/{ecommerce_id}/warehouses/config\n  - GET /v1/configs/exchangeconditions/{ecommerce_id}\n  - GET /v1/configs/exchangeorders/{ecommerce_id}\n  - GET /v1/configs/group-contacts/{ecommerce_group}\n  - GET /v1/configs/instoresettings/{ecommerce_id}\n  - GET /v1/configs/logisticsetting/{ecommerce_id}\n  - GET /v1/configs/product-automations/ecommerce/{ecommerce_id}\n  - GET /v1/configs/product-automations/ecommerces/{ecommerce_id}/flattened\n  - GET /v1/configs/refunds\n  - GET /v1/configs/returnconditions/{ecommerce_id}\n  - GET /v1/configs/risk-exposure-settings/{ecommerce_id}\n  - GET /v1/configs/warehouses/{id}\n  - GET /v1/configs/webhooks/ecommerce/{ecommerce_id}/subscriptions\n  - GET /v1/configs/workflowconfigurations/{ecommerce_id}\n  - GET /v1/ecommerce/{ecommerce_id}/catalog\n  - GET /v1/ecommerce/{ecommerce_id}/stores\n  - GET /v2/configs/ecommerces/{ecommerce_id}/exchanges\n  - GET /v2/configs/ecommerces/{ecommerce_id}/refunds\n\
  \  - GET /v2/configs/ecommerces/{ecommerce_id}/return-conditions\n  - GET /v2/configs/ecommerces/{ecommerce_id}/return-reasons\n  - GET /v2/configs/ecommerces/{ecommerce_id}/warehouses/config\n  - GET /v2/configs/groups/{ecommerce_group}/exchanges\n  - GET /v2/configs/groups/{ecommerce_group}/refunds\n  - GET /v2/configs/groups/{ecommerce_group}/return-conditions\n  - GET /v2/configs/groups/{ecommerce_group}/return-reasons\n  - GET /v2/configs/groups/{ecommerce_group}/warehouses\n  - GET /v2/configs/groups/{ecommerce_group}/warehouses/config\n- name: settings:write\n  title: Write\n  group: Store settings\n  description: Change that configuration.\n  endpoints:\n  - POST /v1/businessrules/ecommerce/{ecommerce_id}/returnamount\n  - PATCH /v1/configs/branding\n  - POST /v1/configs/branding\n  - POST /v1/configs/branding/image\n  - POST /v1/configs/contacts\n  - POST /v1/configs/ecommerce\n  - POST /v1/configs/ecommerces/warehouses/config\n  - POST /v1/configs/exchangeconditions\n  - POST\
  \ /v1/configs/exchangeorders\n  - POST /v1/configs/group-contacts\n  - POST /v1/configs/instoresettings\n  - POST /v1/configs/logisticsetting\n  - POST /v1/configs/product-automations/ecommerce\n  - POST /v1/configs/product-automations/utils/add_section\n  - POST /v1/configs/product-automations/utils/add_setting\n  - POST /v1/configs/refunds\n  - POST /v1/configs/return-reasons\n  - PATCH /v1/configs/returnconditions\n  - POST /v1/configs/returnconditions\n  - POST /v1/configs/risk-exposure-settings\n  - POST /v1/configs/warehouses\n  - PUT /v1/configs/webhooks/ecommerce/{ecommerce_id}/subscriptions\n  - POST /v1/configs/workflowconfigurations\n  - PUT /v1/copies\n  - POST /v2/configs/ecommerces/{ecommerce_id}/exchanges\n  - DELETE /v2/configs/ecommerces/{ecommerce_id}/exchanges/overrides\n  - POST /v2/configs/ecommerces/{ecommerce_id}/refunds\n  - DELETE /v2/configs/ecommerces/{ecommerce_id}/refunds/override\n  - POST /v2/configs/ecommerces/{ecommerce_id}/return-conditions\n  - DELETE\
  \ /v2/configs/ecommerces/{ecommerce_id}/return-conditions/override\n  - POST /v2/configs/ecommerces/{ecommerce_id}/return-reasons\n  - DELETE /v2/configs/ecommerces/{ecommerce_id}/return-reasons/override\n  - POST /v2/configs/ecommerces/{ecommerce_id}/warehouses/config\n  - DELETE /v2/configs/ecommerces/{ecommerce_id}/warehouses/config/override\n  - POST /v2/configs/groups/{ecommerce_group}/exchanges\n  - POST /v2/configs/groups/{ecommerce_group}/refunds\n  - POST /v2/configs/groups/{ecommerce_group}/return-conditions\n  - POST /v2/configs/groups/{ecommerce_group}/return-reasons\n  - POST /v2/configs/groups/{ecommerce_group}/warehouses\n  - POST /v2/configs/groups/{ecommerce_group}/warehouses/config\n  - POST /v2/configs/groups/{ecommerce_group}/warehouses/delete\n- name: credentials:read\n  title: Read\n  group: Credentials\n  description: Your platform and carrier credentials, partner connections and webhook signing secrets.\n  endpoints:\n  - GET /v1/configs/credentials/{ecommerce_id}\n\
  \  - GET /v1/configs/integrations/nango/connections\n  - GET /v1/configs/integrations/nango/groups/{group}/connections\n  - GET /v1/configs/logistics/connections/carriers\n  - GET /v1/configs/logistics/connections/partners\n  - GET /v1/configs/webhooks/ecommerce/{ecommerce_id}/signing-secret\n  - GET /v1/configs/webhooks/ecommerce/{ecommerce_id}/signing-secrets\n  - GET /v1/ecommerce/custom-platform/credentials\n  - GET /v1/ecommerce/custom-platform/credentials/by-shop-id/{shop_id}\n  - GET /v1/ecommerce/salesforce/credentials/{ecommerce_id}\n- name: credentials:write\n  title: Write\n  group: Credentials\n  description: Change them, or connect a platform.\n  endpoints:\n  - POST /v1/analytics/integrations/save\n  - POST /v1/configs/credentials\n  - POST /v1/configs/integrations/nango/connect-session\n  - POST /v1/configs/integrations/nango/connections\n  - DELETE /v1/configs/integrations/nango/connections/{integration}/{connection_id}\n  - DELETE /v1/configs/integrations/nango/groups/{group}/connections/{integration}/{connection_id}\n\
  \  - POST /v1/configs/integrations/nango/groups/{group}/connections/{integration}/{connection_id}/check\n  - POST /v1/configs/integrations/nango/groups/{group}/connections/{integration}/{connection_id}/reconnect-session\n  - PUT /v1/configs/integrations/nango/platform-connection\n  - POST /v1/configs/logistics/connections/carriers\n  - DELETE /v1/configs/logistics/connections/carriers/{id}\n  - POST /v1/configs/logistics/connections/partners\n  - DELETE /v1/configs/logistics/connections/partners/{id}\n  - DELETE /v1/configs/webhooks/ecommerce/{ecommerce_id}/signing-secret\n  - POST /v1/configs/webhooks/ecommerce/{ecommerce_id}/signing-secret\n"
source_yaml_url: https://artifacts.apis.io/rever/scopes/rever-scopes.yml
summary_line: 23 scopes
tags:
- Company
- Returns
- Exchange
- E-Commerce
- Reverse Logistics
- Refunds
- Webhook
- MCP
token_bound: false
token_urls: []
---
