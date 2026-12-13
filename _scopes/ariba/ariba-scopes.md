---
api_specs:
- filename: ariba-invoices-api-openapi.yml
  format: yaml
  label: Ariba Invoices API
  slug: ariba-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-invoices-api-openapi.yml
- filename: ariba-purchase-order-line-items-api-openapi.yml
  format: yaml
  label: Ariba Purchase Order Line Items API
  slug: ariba-purchase-order-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-purchase-order-line-items-api-openapi.yml
- filename: ariba-purchase-orders-api-openapi.yml
  format: yaml
  label: Ariba Purchase Orders API
  slug: ariba-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-purchase-orders-api-openapi.yml
- filename: ariba-receipts-api-openapi.yml
  format: yaml
  label: Ariba Receipts API
  slug: ariba-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-receipts-api-openapi.yml
- filename: ariba-requisitions-api-openapi.yml
  format: yaml
  label: Ariba Requisitions API
  slug: ariba-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-requisitions-api-openapi.yml
- filename: ariba-suppliers-api-openapi.yml
  format: yaml
  label: Ariba Suppliers API
  slug: ariba-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ariba/openapi/ariba-suppliers-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Ariba Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Ariba uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://api.ariba.com/v2/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ariba
provider_slug: ariba
schemes:
- description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client credentials from the SAP Ariba Developer Portal.
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.ariba.com/v2/oauth/token
  name: oauth2
  source: openapi/ariba-invoices-api-openapi.yml
- description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client credentials from the SAP Ariba Developer Portal.
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.ariba.com/v2/oauth/token
  name: oauth2
  source: openapi/ariba-purchase-order-line-items-api-openapi.yml
- description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client credentials from the SAP Ariba Developer Portal.
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.ariba.com/v2/oauth/token
  name: oauth2
  source: openapi/ariba-purchase-orders-api-openapi.yml
- description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client credentials from the SAP Ariba Developer Portal.
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.ariba.com/v2/oauth/token
  name: oauth2
  source: openapi/ariba-receipts-api-openapi.yml
- description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client credentials from the SAP Ariba Developer Portal.
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.ariba.com/v2/oauth/token
  name: oauth2
  source: openapi/ariba-requisitions-api-openapi.yml
- description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client credentials from the SAP Ariba Developer Portal.
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.ariba.com/v2/oauth/token
  name: oauth2
  source: openapi/ariba-suppliers-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: ariba-scopes
source_filename: ariba-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: none\nsource: openapi/ariba-invoices-api-openapi.yml, openapi/ariba-purchase-order-line-items-api-openapi.yml,\n  openapi/ariba-purchase-orders-api-openapi.yml, openapi/ariba-receipts-api-openapi.yml, openapi/ariba-requisitions-api-openapi.yml,\n  openapi/ariba-suppliers-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/ariba-invoices-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.ariba.com/v2/oauth/token\n  description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client\n    credentials from the SAP Ariba Developer Portal.\n- name: oauth2\n  source: openapi/ariba-purchase-order-line-items-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.ariba.com/v2/oauth/token\n  description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client\n    credentials from the SAP Ariba Developer Portal.\n- name: oauth2\n  source:\
  \ openapi/ariba-purchase-orders-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.ariba.com/v2/oauth/token\n  description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client\n    credentials from the SAP Ariba Developer Portal.\n- name: oauth2\n  source: openapi/ariba-receipts-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.ariba.com/v2/oauth/token\n  description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client\n    credentials from the SAP Ariba Developer Portal.\n- name: oauth2\n  source: openapi/ariba-requisitions-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.ariba.com/v2/oauth/token\n  description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client\n    credentials from the SAP Ariba Developer Portal.\n- name: oauth2\n  source: openapi/ariba-suppliers-api-openapi.yml\n  flows:\n  - flow:\
  \ clientCredentials\n    tokenUrl: https://api.ariba.com/v2/oauth/token\n  description: OAuth 2.0 Client Credentials flow for SAP Ariba API authentication. Obtain client\n    credentials from the SAP Ariba Developer Portal.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/ariba/scopes/ariba-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- B2B
- Catalog Management
- Compliance
- Contracts
- Enterprise
- Integration
- Invoicing
- Procurement
- Risk Management
- SAP
- Sourcing
- Spend Analysis
- Supplier Lifecycle
- Suppliers
- Supply Chain
token_bound: false
token_urls:
- https://api.ariba.com/v2/oauth/token
---
