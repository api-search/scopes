---
api_specs:
- filename: loyverse-categories-api-openapi.yml
  format: yaml
  label: Loyverse Categories API
  slug: loyverse-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-categories-api-openapi.yml
- filename: loyverse-customers-api-openapi.yml
  format: yaml
  label: Loyverse Customers API
  slug: loyverse-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-customers-api-openapi.yml
- filename: loyverse-discounts-api-openapi.yml
  format: yaml
  label: Loyverse Discounts API
  slug: loyverse-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-discounts-api-openapi.yml
- filename: loyverse-employees-api-openapi.yml
  format: yaml
  label: Loyverse Employees API
  slug: loyverse-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-employees-api-openapi.yml
- filename: loyverse-inventory-api-openapi.yml
  format: yaml
  label: Loyverse Inventory API
  slug: loyverse-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-inventory-api-openapi.yml
- filename: loyverse-items-api-openapi.yml
  format: yaml
  label: Loyverse Items API
  slug: loyverse-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-items-api-openapi.yml
- filename: loyverse-merchants-api-openapi.yml
  format: yaml
  label: Loyverse Merchants API
  slug: loyverse-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-merchants-api-openapi.yml
- filename: loyverse-modifiers-api-openapi.yml
  format: yaml
  label: Loyverse Modifiers API
  slug: loyverse-modifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-modifiers-api-openapi.yml
- filename: loyverse-payment-types-api-openapi.yml
  format: yaml
  label: Loyverse Payment Types API
  slug: loyverse-payment-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-payment-types-api-openapi.yml
- filename: loyverse-pos-devices-api-openapi.yml
  format: yaml
  label: Loyverse POS Devices API
  slug: loyverse-pos-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-pos-devices-api-openapi.yml
- filename: loyverse-receipts-api-openapi.yml
  format: yaml
  label: Loyverse Receipts API
  slug: loyverse-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-receipts-api-openapi.yml
- filename: loyverse-shifts-api-openapi.yml
  format: yaml
  label: Loyverse Shifts API
  slug: loyverse-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-shifts-api-openapi.yml
- filename: loyverse-stores-api-openapi.yml
  format: yaml
  label: Loyverse Stores API
  slug: loyverse-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-stores-api-openapi.yml
- filename: loyverse-suppliers-api-openapi.yml
  format: yaml
  label: Loyverse Suppliers API
  slug: loyverse-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-suppliers-api-openapi.yml
- filename: loyverse-taxes-api-openapi.yml
  format: yaml
  label: Loyverse Taxes API
  slug: loyverse-taxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loyverse/openapi/loyverse-taxes-api-openapi.yml
authorization_urls:
- https://api.loyverse.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Loyverse Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Loyverse publishes 12 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Loyverse API on a user''s behalf.


  Tokens are issued from https://api.loyverse.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Loyverse
provider_slug: loyverse
schemes:
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-categories-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-customers-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-discounts-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-employees-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-inventory-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-items-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-merchants-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-modifiers-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-payment-types-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-pos-devices-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-receipts-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-shifts-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-stores-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-suppliers-api-openapi.yml
- flows:
  - authorizationUrl: https://api.loyverse.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.loyverse.com/oauth/token
  name: oauth2
  source: openapi/loyverse-taxes-api-openapi.yml
scope_count: 12
scope_names:
- CUSTOMERS_READ
- CUSTOMERS_WRITE
- EMPLOYEES_READ
- INVENTORY_READ
- INVENTORY_WRITE
- ITEMS_READ
- ITEMS_WRITE
- MERCHANT_READ
- PAYMENT_TYPES_READ
- RECEIPTS_READ
- RECEIPTS_WRITE
- STORES_READ
scopes:
- description: Read customers and loyalty data.
  flows:
  - authorizationCode
  scope: CUSTOMERS_READ
- description: Create and update customers.
  flows:
  - authorizationCode
  scope: CUSTOMERS_WRITE
- description: Read employees.
  flows:
  - authorizationCode
  scope: EMPLOYEES_READ
- description: Read inventory levels.
  flows:
  - authorizationCode
  scope: INVENTORY_READ
- description: Update inventory levels.
  flows:
  - authorizationCode
  scope: INVENTORY_WRITE
- description: Read items and catalog objects.
  flows:
  - authorizationCode
  scope: ITEMS_READ
- description: Create and update items and catalog objects.
  flows:
  - authorizationCode
  scope: ITEMS_WRITE
- description: Read merchant and store information.
  flows:
  - authorizationCode
  scope: MERCHANT_READ
- description: Read payment types.
  flows:
  - authorizationCode
  scope: PAYMENT_TYPES_READ
- description: Read receipts.
  flows:
  - authorizationCode
  scope: RECEIPTS_READ
- description: Create receipts.
  flows:
  - authorizationCode
  scope: RECEIPTS_WRITE
- description: Read stores.
  flows:
  - authorizationCode
  scope: STORES_READ
slug: loyverse-scopes
source_filename: loyverse-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/loyverse-categories-api-openapi.yml, openapi/loyverse-customers-api-openapi.yml,\n  openapi/loyverse-discounts-api-openapi.yml, openapi/loyverse-employees-api-openapi.yml, openapi/loyverse-inventory-api-openapi.yml,\n  openapi/loyverse-items-api-openapi.yml, openapi/loyverse-merchants-api-openapi.yml, openapi/loyverse-modifiers-api-openapi.yml,\n  openapi/loyverse-payment-types-api-openapi.yml, openapi/loyverse-pos-devices-api-openapi.yml,\n  openapi/loyverse-receipts-api-openapi.yml, openapi/loyverse-shifts-api-openapi.yml, openapi/loyverse-stores-api-openapi.yml,\n  openapi/loyverse-suppliers-api-openapi.yml, openapi/loyverse-taxes-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/loyverse-categories-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-customers-api-openapi.yml\n\
  \  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-discounts-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-employees-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-inventory-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-items-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n\
  \    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-merchants-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-modifiers-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-payment-types-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-pos-devices-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-receipts-api-openapi.yml\n\
  \  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-shifts-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-stores-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-suppliers-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl: https://api.loyverse.com/oauth/token\n- name: oauth2\n  source: openapi/loyverse-taxes-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.loyverse.com/oauth/authorize\n    tokenUrl:\
  \ https://api.loyverse.com/oauth/token\nscopes:\n- scope: CUSTOMERS_READ\n  description: Read customers and loyalty data.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n- scope: CUSTOMERS_WRITE\n  description: Create and update customers.\n  flows:\n  - authorizationCode\n  sources:\n  -\
  \ openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n- scope: EMPLOYEES_READ\n  description: Read employees.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n\
  \  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n- scope: INVENTORY_READ\n  description: Read inventory levels.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n\
  \  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n- scope: INVENTORY_WRITE\n  description: Update inventory levels.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n\
  \  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n- scope: ITEMS_READ\n  description: Read items and catalog objects.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n- scope: ITEMS_WRITE\n  description:\
  \ Create and update items and catalog objects.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n- scope: MERCHANT_READ\n  description: Read merchant and store information.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n\
  \  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n- scope: PAYMENT_TYPES_READ\n  description: Read payment types.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n\
  \  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n- scope: RECEIPTS_READ\n  description: Read receipts.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n\
  \  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n- scope: RECEIPTS_WRITE\n  description: Create receipts.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n\
  \  - openapi/loyverse-taxes-api-openapi.yml\n- scope: STORES_READ\n  description: Read stores.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/loyverse-categories-api-openapi.yml\n  - openapi/loyverse-customers-api-openapi.yml\n  - openapi/loyverse-discounts-api-openapi.yml\n  - openapi/loyverse-employees-api-openapi.yml\n  - openapi/loyverse-inventory-api-openapi.yml\n  - openapi/loyverse-items-api-openapi.yml\n  - openapi/loyverse-merchants-api-openapi.yml\n  - openapi/loyverse-modifiers-api-openapi.yml\n  - openapi/loyverse-payment-types-api-openapi.yml\n  - openapi/loyverse-pos-devices-api-openapi.yml\n  - openapi/loyverse-receipts-api-openapi.yml\n  - openapi/loyverse-shifts-api-openapi.yml\n  - openapi/loyverse-stores-api-openapi.yml\n  - openapi/loyverse-suppliers-api-openapi.yml\n  - openapi/loyverse-taxes-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/loyverse/scopes/loyverse-scopes.yml
summary_line: 12 scopes · authorizationCode
tags:
- Point-of-Sale
- Retail
- Inventory
- Cafe and Restaurant
- Loyalty
- Payments
- Commerce
token_bound: false
token_urls:
- https://api.loyverse.com/oauth/token
---
