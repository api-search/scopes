---
api_specs:
- filename: tabula-auth-api-openapi.yml
  format: yaml
  label: Tabula Auth API
  slug: tabula-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-auth-api-openapi.yml
- filename: tabula-cash-books-api-openapi.yml
  format: yaml
  label: Tabula Cash books API
  slug: tabula-cash-books-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-cash-books-api-openapi.yml
- filename: tabula-customer-invoices-api-openapi.yml
  format: yaml
  label: Tabula Customer invoices API
  slug: tabula-customer-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-customer-invoices-api-openapi.yml
- filename: tabula-documents-api-openapi.yml
  format: yaml
  label: Tabula Documents API
  slug: tabula-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-documents-api-openapi.yml
- filename: tabula-invoice-settings-api-openapi.yml
  format: yaml
  label: Tabula Invoice settings API
  slug: tabula-invoice-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-invoice-settings-api-openapi.yml
- filename: tabula-payment-reminders-api-openapi.yml
  format: yaml
  label: Tabula Payment reminders API
  slug: tabula-payment-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-payment-reminders-api-openapi.yml
- filename: tabula-products-api-openapi.yml
  format: yaml
  label: Tabula Products API
  slug: tabula-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-products-api-openapi.yml
- filename: tabula-recurring-invoices-api-openapi.yml
  format: yaml
  label: Tabula Recurring invoices API
  slug: tabula-recurring-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-recurring-invoices-api-openapi.yml
- filename: tabula-sales-documents-api-openapi.yml
  format: yaml
  label: Tabula Sales documents API
  slug: tabula-sales-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tabula/openapi/tabula-sales-documents-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.tabula.de/docs/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Tabula Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to company API keys (bearer), not OAuth tokens. You can only grant scopes your own role in Tabula allows; a request the key's scopes do not cover fails with 403 insufficient_scope.
oauth_evidence: true
overview: 'Tabula publishes 14 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tabula API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tabula
provider_slug: tabula
schemes: []
scope_count: 14
scope_names:
- documents:read
- documents:write
- folders:write
- cash-books:read
- cash-books:write
- payments:write
- outgoing-documents:write
- invoice-settings:read
- invoice-settings:write
- products:read
- products:write
- openid
- offline_access
- datev:company-store:write
scopes:
- description: Reading uploads, upload batches, folders and the documents in them.
  flows: []
  scope: documents:read
- description: Uploading documents and ZIP archives, and moving documents into folders.
  flows: []
  scope: documents:write
- description: Creating, renaming, moving and deleting folders.
  flows: []
  scope: folders:write
- description: Reading cash books and register exports.
  flows: []
  scope: cash-books:read
- description: Uploading register exports (DSFinV-K or SumUp POS) into a cash book.
  flows: []
  scope: cash-books:write
- description: Uploading SEPA payment files, together with documents:write.
  flows: []
  scope: payments:write
- description: Creating, changing, issuing, cancelling and sending customer invoices, sales documents, payment reminders and recurring invoices, and deleting drafts. Deleting also needs the delete permission in Tabula.
  flows: []
  scope: outgoing-documents:write
- description: Reading invoice settings, number sequences and templates.
  flows: []
  scope: invoice-settings:read
- description: Changing invoice settings, the logo, number sequences and templates.
  flows: []
  scope: invoice-settings:write
- description: Reading products.
  flows: []
  scope: products:read
- description: Creating, changing, deleting and importing products.
  flows: []
  scope: products:write
- description: Advertised in scopes_supported of the OAuth authorization server metadata (OAuth 2.0 for the MCP server); not described in the docs.
  flows: []
  scope: openid
- description: Advertised in scopes_supported of the OAuth authorization server metadata (OAuth 2.0 for the MCP server); not described in the docs.
  flows: []
  scope: offline_access
- description: Advertised in scopes_supported of the OAuth authorization server metadata (OAuth 2.0 for the MCP server); not described in the docs.
  flows: []
  scope: datev:company-store:write
slug: tabula-scopes
source_filename: tabula-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Tabula API key scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.tabula.de/docs/authentication\ndocs: https://docs.tabula.de/docs/authentication\nnote: Scopes are attached to company API keys (bearer), not OAuth tokens. You can only grant scopes your own role in Tabula allows; a request the key's scopes do not cover fails with 403 insufficient_scope.\nscopes:\n- name: documents:read\n  description: Reading uploads, upload batches, folders and the documents in them.\n- name: documents:write\n  description: Uploading documents and ZIP archives, and moving documents into folders.\n- name: folders:write\n  description: Creating, renaming, moving and deleting folders.\n- name: cash-books:read\n  description: Reading cash books and register exports.\n- name: cash-books:write\n  description: Uploading register exports (DSFinV-K or SumUp POS) into a cash book.\n- name: payments:write\n  description: Uploading SEPA payment files, together with documents:write.\n\
  - name: outgoing-documents:write\n  description: Creating, changing, issuing, cancelling and sending customer invoices, sales documents, payment reminders and recurring invoices, and deleting drafts. Deleting also needs the delete permission in Tabula.\n- name: invoice-settings:read\n  description: Reading invoice settings, number sequences and templates.\n- name: invoice-settings:write\n  description: Changing invoice settings, the logo, number sequences and templates.\n- name: products:read\n  description: Reading products.\n- name: products:write\n  description: Creating, changing, deleting and importing products.\n- name: openid\n  description: Advertised in scopes_supported of the OAuth authorization server metadata (OAuth 2.0 for the MCP server); not described in the docs.\n  source: https://api.tabula.de/.well-known/oauth-authorization-server/api/auth\n- name: offline_access\n  description: Advertised in scopes_supported of the OAuth authorization server metadata (OAuth 2.0 for\
  \ the MCP server); not described in the docs.\n  source: https://api.tabula.de/.well-known/oauth-authorization-server/api/auth\n- name: datev:company-store:write\n  description: Advertised in scopes_supported of the OAuth authorization server metadata (OAuth 2.0 for the MCP server); not described in the docs.\n  source: https://api.tabula.de/.well-known/oauth-authorization-server/api/auth\noauth:\n  authorization_server: https://api.tabula.de/api/auth\n  metadata: well-known/tabula-api-oauth-authorization-server.json\n  note: OAuth 2.0 (authorization code + refresh token, PKCE-capable public clients) protects the MCP resource https://api.tabula.de/mcp; documents:read and documents:write are shared with API-key scopes.\n"
source_yaml_url: https://artifacts.apis.io/tabula/scopes/tabula-scopes.yml
summary_line: 14 scopes
tags:
- Company
- Accounting
- Bookkeeping
- E-Invoicing
- Invoicing
- Tax
- Artificial Intelligence
- Germany
- DATEV
token_bound: false
token_urls: []
---
