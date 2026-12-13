---
api_specs:
- filename: demandware-organizations-api-openapi.yml
  format: yaml
  label: Demandware Organizations API
  slug: demandware-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandware/openapi/demandware-organizations-api-openapi.yml
authorization_urls: []
description: OAuth scope model for Salesforce B2C Commerce (Demandware). SCAPI encodes access as OAuth scopes carried in the JWT access token. Scopes combine a tenant filter and an API family; the exact scope list is tenant- and API-specific and is managed in Account Manager / SLAS rather than published as a fixed enumeration. Documented from the SCAPI authorization guides; no spec-declared scope map is in the repo, so representative scope families are captured rather than a full list.
docs: https://developer.salesforce.com/docs/commerce/commerce-api/guide/authorization.html
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: Demandware Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Demandware publishes 39 OAuth 2.0 scopes via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Demandware API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Demandware
provider_slug: demandware
schemes:
- docs: https://developer.salesforce.com/docs/commerce/commerce-api/guide/slas.html
  flows:
  - authorizationCode
  - clientCredentials
  name: SLAS
- docs: https://developer.salesforce.com/docs/commerce/commerce-api/guide/authorization-for-admin-apis.html
  flows:
  - clientCredentials
  name: Account Manager
scope_count: 39
scope_names:
- sfcc.pwdless_login
- sfcc.session_bridge
- sfcc.shopper-availability
- sfcc.shopper-baskets-orders
- sfcc.shopper-baskets-orders.rw
- sfcc.shopper-categories
- sfcc.shopper-configurations
- sfcc.shopper-consents
- sfcc.shopper-consents.rw
- sfcc.shopper-context
- sfcc.shopper-context.rw
- sfcc.shopper-customers.login
- sfcc.shopper-customers.register
- sfcc.shopper-delivery-estimates
- sfcc.shopper-experience
- sfcc.shopper-experience.contents
- sfcc.shopper-experience.folders
- sfcc.shopper-experience.pages
- sfcc.shopper-experience.qualifiers
- sfcc.shopper-gift-certificates
- sfcc.shopper-myaccount
- sfcc.shopper-myaccount.addresses
- sfcc.shopper-myaccount.addresses.rw
- sfcc.shopper-myaccount.baskets
- sfcc.shopper-myaccount.orders
- sfcc.shopper-myaccount.paymentinstruments
- sfcc.shopper-myaccount.paymentinstruments.rw
- sfcc.shopper-myaccount.productlists
- sfcc.shopper-myaccount.productlists.rw
- sfcc.shopper-myaccount.rw
- sfcc.shopper-product-search
- sfcc.shopper-productlists
- sfcc.shopper-products
- sfcc.shopper-promotions
- sfcc.shopper-seo
- sfcc.shopper-standard
- sfcc.shopper-stores
- sfcc.ta_ext_on_behalf_of
- sfcc.ts_ext_on_behalf_of
scopes:
- description: Passwordless Login scope
  flows: []
  scope: sfcc.pwdless_login
- description: Session Bridge scope
  flows: []
  scope: sfcc.session_bridge
- description: scope granting read-access to shopper availability endpoints
  flows: []
  scope: sfcc.shopper-availability
- description: Scope granting read-access to shopper basket or orders endpoints
  flows: []
  scope: sfcc.shopper-baskets-orders
- description: Scope granting read and write access to shopper basket or orders endpoints
  flows: []
  scope: sfcc.shopper-baskets-orders.rw
- description: scope granting read-access to category endpoints
  flows: []
  scope: sfcc.shopper-categories
- description: Shopper Configurations READONLY
  flows: []
  scope: sfcc.shopper-configurations
- description: Allows read operations on shopper consents
  flows: []
  scope: sfcc.shopper-consents
- description: Allows read/write operations on shopper consents
  flows: []
  scope: sfcc.shopper-consents.rw
- description: Shopper Context READONLY
  flows: []
  scope: sfcc.shopper-context
- description: Shopper Context
  flows: []
  scope: sfcc.shopper-context.rw
- description: Shopper Customers Login scope READONLY
  flows: []
  scope: sfcc.shopper-customers.login
- description: Shopper Customers Register scope READONLY
  flows: []
  scope: sfcc.shopper-customers.register
- description: scope granting read-access to shopper delivery estimates endpoints
  flows: []
  scope: sfcc.shopper-delivery-estimates
- description: Shopper Experience scope READONLY
  flows: []
  scope: sfcc.shopper-experience
- description: Shopper Experience scope READONLY for contents
  flows: []
  scope: sfcc.shopper-experience.contents
- description: Shopper Experience scope READONLY for folders
  flows: []
  scope: sfcc.shopper-experience.folders
- description: Shopper Experience scope READONLY for pages
  flows: []
  scope: sfcc.shopper-experience.pages
- description: Shopper Experience scope for resolving qualifiers
  flows: []
  scope: sfcc.shopper-experience.qualifiers
- description: Allows read operations on shopper gift certificates
  flows: []
  scope: sfcc.shopper-gift-certificates
- description: Shopper MyAccount scope READONLY
  flows: []
  scope: sfcc.shopper-myaccount
- description: Shopper MyAccount Addresses scope READONLY
  flows: []
  scope: sfcc.shopper-myaccount.addresses
- description: Shopper MyAccount Addresses scope
  flows: []
  scope: sfcc.shopper-myaccount.addresses.rw
- description: Shopper MyAccount Baskets scope READONLY
  flows: []
  scope: sfcc.shopper-myaccount.baskets
- description: Shopper MyAccount Orders scope READONLY
  flows: []
  scope: sfcc.shopper-myaccount.orders
- description: Shopper MyAccount PaymentInstruments scope READONLY
  flows: []
  scope: sfcc.shopper-myaccount.paymentinstruments
- description: Shopper MyAccount PaymentInstruments scope
  flows: []
  scope: sfcc.shopper-myaccount.paymentinstruments.rw
- description: Shopper MyAccount ProductLists scope READONLY
  flows: []
  scope: sfcc.shopper-myaccount.productlists
- description: Shopper MyAccount ProductLists scope
  flows: []
  scope: sfcc.shopper-myaccount.productlists.rw
- description: Shopper MyAccount scope
  flows: []
  scope: sfcc.shopper-myaccount.rw
- description: Allows read operations on shopper search.
  flows: []
  scope: sfcc.shopper-product-search
- description: Shopper ProductLists scope READONLY
  flows: []
  scope: sfcc.shopper-productlists
- description: scope granting read-access to product endpoints
  flows: []
  scope: sfcc.shopper-products
- description: Allows read operations on shopper promotions
  flows: []
  scope: sfcc.shopper-promotions
- description: Allows read operations on shopper seo.
  flows: []
  scope: sfcc.shopper-seo
- description: scope granting read-access to standard shopper endpoints
  flows: []
  scope: sfcc.shopper-standard
- description: Allows read operations on shopper-stores
  flows: []
  scope: sfcc.shopper-stores
- description: Trusted Agent External On Behalf Of scope
  flows: []
  scope: sfcc.ta_ext_on_behalf_of
- description: Trusted System External On Behalf Of scope
  flows: []
  scope: sfcc.ts_ext_on_behalf_of
slug: demandware-scopes
source_filename: demandware-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-18'\nmethod: searched\nsource: https://developer.salesforce.com/docs/commerce/commerce-api/guide/authorization.html\n  ; scopes read from components.securitySchemes in openapi/demandware-*-openapi.yml\n  (SalesforceCommerceCloud/commerce-sdk-isomorphic)\ndocs: https://developer.salesforce.com/docs/commerce/commerce-api/guide/authorization.html\ndescription: OAuth scope model for Salesforce B2C Commerce (Demandware). SCAPI encodes\n  access as OAuth scopes carried in the JWT access token. Scopes combine a tenant\n  filter and an API family; the exact scope list is tenant- and API-specific and is\n  managed in Account Manager / SLAS rather than published as a fixed enumeration.\n  Documented from the SCAPI authorization guides; no spec-declared scope map is in\n  the repo, so representative scope families are captured rather than a full list.\nschemes:\n- name: SLAS\n  flows:\n  - authorizationCode\n  - clientCredentials\n  docs: https://developer.salesforce.com/docs/commerce/commerce-api/guide/slas.html\n\
  - name: Account Manager\n  flows:\n  - clientCredentials\n  docs: https://developer.salesforce.com/docs/commerce/commerce-api/guide/authorization-for-admin-apis.html\nscope_families:\n- scope: sfcc.shopper-*\n  description: Shopper API scope family (e.g. sfcc.shopper-products, sfcc.shopper-baskets,\n    sfcc.shopper-orders, sfcc.shopper-customers) granted via SLAS tokens.\n  audience: shopper\n- scope: sfcc.<resource>.rw / .r\n  description: Admin API scope family granting read (.r) or read-write (.rw) access\n    to a resource, granted via Account Manager tokens (e.g. sfcc.orders.rw, sfcc.catalogs.rw,\n    sfcc.products.r).\n  audience: admin\nnotes: Scope strings are tenant-scoped and configured per API client. See the SCAPI\n  authorization guide and each API reference for the exact scope required by an operation.\nscopes:\n- name: sfcc.pwdless_login\n  description: Passwordless Login scope\n  spec: demandware-auth-v1-openapi.yml\n- name: sfcc.session_bridge\n  description: Session\
  \ Bridge scope\n  spec: demandware-auth-v1-openapi.yml\n- name: sfcc.shopper-availability\n  description: scope granting read-access to shopper availability endpoints\n  spec: demandware-shopper-availability-v1-openapi.yml\n- name: sfcc.shopper-baskets-orders\n  description: Scope granting read-access to shopper basket or orders endpoints\n  spec: demandware-shopper-baskets-v2-openapi.yml\n- name: sfcc.shopper-baskets-orders.rw\n  description: Scope granting read and write access to shopper basket or orders endpoints\n  spec: demandware-shopper-baskets-v2-openapi.yml\n- name: sfcc.shopper-categories\n  description: scope granting read-access to category endpoints\n  spec: demandware-shopper-products-v1-openapi.yml\n- name: sfcc.shopper-configurations\n  description: Shopper Configurations READONLY\n  spec: demandware-shopper-configurations-v1-openapi.yml\n- name: sfcc.shopper-consents\n  description: Allows read operations on shopper consents\n  spec: demandware-shopper-consents-v1-openapi.yml\n\
  - name: sfcc.shopper-consents.rw\n  description: Allows read/write operations on shopper consents\n  spec: demandware-shopper-consents-v1-openapi.yml\n- name: sfcc.shopper-context\n  description: Shopper Context READONLY\n  spec: demandware-shopper-context-v1-openapi.yml\n- name: sfcc.shopper-context.rw\n  description: Shopper Context\n  spec: demandware-shopper-context-v1-openapi.yml\n- name: sfcc.shopper-customers.login\n  description: Shopper Customers Login scope READONLY\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-customers.register\n  description: Shopper Customers Register scope READONLY\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-delivery-estimates\n  description: scope granting read-access to shopper delivery estimates endpoints\n  spec: demandware-shopper-delivery-estimates-v1-openapi.yml\n- name: sfcc.shopper-experience\n  description: Shopper Experience scope READONLY\n  spec: demandware-shopper-experience-v1-openapi.yml\n\
  - name: sfcc.shopper-experience.contents\n  description: Shopper Experience scope READONLY for contents\n  spec: demandware-shopper-experience-v1-openapi.yml\n- name: sfcc.shopper-experience.folders\n  description: Shopper Experience scope READONLY for folders\n  spec: demandware-shopper-experience-v1-openapi.yml\n- name: sfcc.shopper-experience.pages\n  description: Shopper Experience scope READONLY for pages\n  spec: demandware-shopper-experience-v1-openapi.yml\n- name: sfcc.shopper-experience.qualifiers\n  description: Shopper Experience scope for resolving qualifiers\n  spec: demandware-shopper-experience-v1-openapi.yml\n- name: sfcc.shopper-gift-certificates\n  description: Allows read operations on shopper gift certificates\n  spec: demandware-shopper-gift-certificates-v1-openapi.yml\n- name: sfcc.shopper-myaccount\n  description: Shopper MyAccount scope READONLY\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-myaccount.addresses\n  description: Shopper\
  \ MyAccount Addresses scope READONLY\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-myaccount.addresses.rw\n  description: Shopper MyAccount Addresses scope\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-myaccount.baskets\n  description: Shopper MyAccount Baskets scope READONLY\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-myaccount.orders\n  description: Shopper MyAccount Orders scope READONLY\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-myaccount.paymentinstruments\n  description: Shopper MyAccount PaymentInstruments scope READONLY\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-myaccount.paymentinstruments.rw\n  description: Shopper MyAccount PaymentInstruments scope\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-myaccount.productlists\n  description: Shopper MyAccount ProductLists scope READONLY\n  spec: demandware-shopper-customers-v1-openapi.yml\n\
  - name: sfcc.shopper-myaccount.productlists.rw\n  description: Shopper MyAccount ProductLists scope\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-myaccount.rw\n  description: Shopper MyAccount scope\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-product-search\n  description: Allows read operations on shopper search.\n  spec: demandware-shopper-search-v1-openapi.yml\n- name: sfcc.shopper-productlists\n  description: Shopper ProductLists scope READONLY\n  spec: demandware-shopper-customers-v1-openapi.yml\n- name: sfcc.shopper-products\n  description: scope granting read-access to product endpoints\n  spec: demandware-shopper-products-v1-openapi.yml\n- name: sfcc.shopper-promotions\n  description: Allows read operations on shopper promotions\n  spec: demandware-shopper-promotions-v1-openapi.yml\n- name: sfcc.shopper-seo\n  description: Allows read operations on shopper seo.\n  spec: demandware-shopper-seo-v1-openapi.yml\n- name: sfcc.shopper-standard\n\
  \  description: scope granting read-access to standard shopper endpoints\n  spec: demandware-shopper-delivery-estimates-v1-openapi.yml\n- name: sfcc.shopper-stores\n  description: Allows read operations on shopper-stores\n  spec: demandware-shopper-stores-v1-openapi.yml\n- name: sfcc.ta_ext_on_behalf_of\n  description: Trusted Agent External On Behalf Of scope\n  spec: demandware-auth-v1-openapi.yml\n- name: sfcc.ts_ext_on_behalf_of\n  description: Trusted System External On Behalf Of scope\n  spec: demandware-auth-v1-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/demandware/scopes/demandware-scopes.yml
summary_line: 39 scopes · authorizationCode/clientCredentials
tags:
- Company
- Commerce
- E-Commerce
- Retail
- Commerce Cloud
- Storefront
- Shopper
- Catalog
- Order
- Software-as-a-Service
- Salesforce
token_bound: false
token_urls: []
---
