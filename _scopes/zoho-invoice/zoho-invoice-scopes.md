---
api_specs:
- filename: zoho-invoice-contacts-api-openapi.yml
  format: yaml
  label: Zoho Invoice Contacts API
  slug: zoho-invoice-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-contacts-api-openapi.yml
- filename: zoho-invoice-credit-notes-api-openapi.yml
  format: yaml
  label: Zoho Invoice Credit Notes API
  slug: zoho-invoice-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-credit-notes-api-openapi.yml
- filename: zoho-invoice-estimates-api-openapi.yml
  format: yaml
  label: Zoho Invoice Estimates API
  slug: zoho-invoice-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-estimates-api-openapi.yml
- filename: zoho-invoice-invoices-api-openapi.yml
  format: yaml
  label: Zoho Invoice Invoices API
  slug: zoho-invoice-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-invoices-api-openapi.yml
- filename: zoho-invoice-organizations-api-openapi.yml
  format: yaml
  label: Zoho Invoice Organizations API
  slug: zoho-invoice-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-invoice/openapi/zoho-invoice-organizations-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.zoho.com/invoice/api/v3/oauth/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Zoho Invoice Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Zoho Invoice publishes 33 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Zoho Invoice API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Zoho Invoice
provider_slug: zoho-invoice
schemes: []
scope_count: 33
scope_names:
- ZohoInvoice.contacts.Create
- ZohoInvoice.contacts.UPDATE
- ZohoInvoice.contacts.READ
- ZohoInvoice.contacts.DELETE
- ZohoInvoice.settings.Create
- ZohoInvoice.settings.UPDATE
- ZohoInvoice.settings.READ
- ZohoInvoice.settings.DELETE
- ZohoInvoice.estimates.Create
- ZohoInvoice.estimates.UPDATE
- ZohoInvoice.estimates.READ
- ZohoInvoice.estimates.DELETE
- ZohoInvoice.invoices.Create
- ZohoInvoice.invoices.UPDATE
- ZohoInvoice.invoices.READ
- ZohoInvoice.invoices.DELETE
- ZohoInvoice.customerpayments.Create
- ZohoInvoice.customerpayments.UPDATE
- ZohoInvoice.customerpayments.READ
- ZohoInvoice.customerpayments.DELETE
- ZohoInvoice.creditnotes.Create
- ZohoInvoice.creditnotes.UPDATE
- ZohoInvoice.creditnotes.READ
- ZohoInvoice.creditnotes.DELETE
- ZohoInvoice.projects.Create
- ZohoInvoice.projects.UPDATE
- ZohoInvoice.projects.READ
- ZohoInvoice.projects.DELETE
- ZohoInvoice.expenses.Create
- ZohoInvoice.expenses.UPDATE
- ZohoInvoice.expenses.READ
- ZohoInvoice.expenses.DELETE
- ZohoInvoice.fullaccess.all
scopes:
- description: To access contacts related APIs (Create)
  flows: []
  scope: ZohoInvoice.contacts.Create
- description: To access contacts related APIs (UPDATE)
  flows: []
  scope: ZohoInvoice.contacts.UPDATE
- description: To access contacts related APIs (READ)
  flows: []
  scope: ZohoInvoice.contacts.READ
- description: To access contacts related APIs (DELETE)
  flows: []
  scope: ZohoInvoice.contacts.DELETE
- description: To access items, expense categories, users, taxes, currencies related APIs (Create)
  flows: []
  scope: ZohoInvoice.settings.Create
- description: To access items, expense categories, users, taxes, currencies related APIs (UPDATE)
  flows: []
  scope: ZohoInvoice.settings.UPDATE
- description: To access items, expense categories, users, taxes, currencies related APIs (READ)
  flows: []
  scope: ZohoInvoice.settings.READ
- description: To access items, expense categories, users, taxes, currencies related APIs (DELETE)
  flows: []
  scope: ZohoInvoice.settings.DELETE
- description: To access estimates related APIs (Create)
  flows: []
  scope: ZohoInvoice.estimates.Create
- description: To access estimates related APIs (UPDATE)
  flows: []
  scope: ZohoInvoice.estimates.UPDATE
- description: To access estimates related APIs (READ)
  flows: []
  scope: ZohoInvoice.estimates.READ
- description: To access estimates related APIs (DELETE)
  flows: []
  scope: ZohoInvoice.estimates.DELETE
- description: To access invoices related APIs (Create)
  flows: []
  scope: ZohoInvoice.invoices.Create
- description: To access invoices related APIs (UPDATE)
  flows: []
  scope: ZohoInvoice.invoices.UPDATE
- description: To access invoices related APIs (READ)
  flows: []
  scope: ZohoInvoice.invoices.READ
- description: To access invoices related APIs (DELETE)
  flows: []
  scope: ZohoInvoice.invoices.DELETE
- description: To access customer payments related APIs (Create)
  flows: []
  scope: ZohoInvoice.customerpayments.Create
- description: To access customer payments related APIs (UPDATE)
  flows: []
  scope: ZohoInvoice.customerpayments.UPDATE
- description: To access customer payments related APIs (READ)
  flows: []
  scope: ZohoInvoice.customerpayments.READ
- description: To access customer payments related APIs (DELETE)
  flows: []
  scope: ZohoInvoice.customerpayments.DELETE
- description: creditnotes related APIs (Create)
  flows: []
  scope: ZohoInvoice.creditnotes.Create
- description: creditnotes related APIs (UPDATE)
  flows: []
  scope: ZohoInvoice.creditnotes.UPDATE
- description: creditnotes related APIs (READ)
  flows: []
  scope: ZohoInvoice.creditnotes.READ
- description: creditnotes related APIs (DELETE)
  flows: []
  scope: ZohoInvoice.creditnotes.DELETE
- description: projects related APIs (Create)
  flows: []
  scope: ZohoInvoice.projects.Create
- description: projects related APIs (UPDATE)
  flows: []
  scope: ZohoInvoice.projects.UPDATE
- description: projects related APIs (READ)
  flows: []
  scope: ZohoInvoice.projects.READ
- description: projects related APIs (DELETE)
  flows: []
  scope: ZohoInvoice.projects.DELETE
- description: expenses related APIs (Create)
  flows: []
  scope: ZohoInvoice.expenses.Create
- description: expenses related APIs (UPDATE)
  flows: []
  scope: ZohoInvoice.expenses.UPDATE
- description: expenses related APIs (READ)
  flows: []
  scope: ZohoInvoice.expenses.READ
- description: expenses related APIs (DELETE)
  flows: []
  scope: ZohoInvoice.expenses.DELETE
- description: Full access to all Zoho Invoice APIs
  flows: []
  scope: ZohoInvoice.fullaccess.all
slug: zoho-invoice-scopes
source_filename: zoho-invoice-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Zoho Invoice OAuth scopes\ngenerated: '2026-11-25'\nmethod: searched\nsource: https://www.zoho.com/invoice/api/v3/oauth/\ndocs: https://www.zoho.com/invoice/api/v3/oauth/\nformat: ZohoInvoice.<scope>.<operation>\nscopes:\n- name: ZohoInvoice.contacts.Create\n  group: contacts\n  description: To access contacts related APIs (Create)\n- name: ZohoInvoice.contacts.UPDATE\n  group: contacts\n  description: To access contacts related APIs (UPDATE)\n- name: ZohoInvoice.contacts.READ\n  group: contacts\n  description: To access contacts related APIs (READ)\n- name: ZohoInvoice.contacts.DELETE\n  group: contacts\n  description: To access contacts related APIs (DELETE)\n- name: ZohoInvoice.settings.Create\n  group: settings\n  description: To access items, expense categories, users, taxes, currencies related\n    APIs (Create)\n- name: ZohoInvoice.settings.UPDATE\n  group: settings\n  description: To access items, expense categories, users, taxes, currencies related\n    APIs\
  \ (UPDATE)\n- name: ZohoInvoice.settings.READ\n  group: settings\n  description: To access items, expense categories, users, taxes, currencies related\n    APIs (READ)\n- name: ZohoInvoice.settings.DELETE\n  group: settings\n  description: To access items, expense categories, users, taxes, currencies related\n    APIs (DELETE)\n- name: ZohoInvoice.estimates.Create\n  group: estimates\n  description: To access estimates related APIs (Create)\n- name: ZohoInvoice.estimates.UPDATE\n  group: estimates\n  description: To access estimates related APIs (UPDATE)\n- name: ZohoInvoice.estimates.READ\n  group: estimates\n  description: To access estimates related APIs (READ)\n- name: ZohoInvoice.estimates.DELETE\n  group: estimates\n  description: To access estimates related APIs (DELETE)\n- name: ZohoInvoice.invoices.Create\n  group: invoices\n  description: To access invoices related APIs (Create)\n- name: ZohoInvoice.invoices.UPDATE\n  group: invoices\n  description: To access invoices related\
  \ APIs (UPDATE)\n- name: ZohoInvoice.invoices.READ\n  group: invoices\n  description: To access invoices related APIs (READ)\n- name: ZohoInvoice.invoices.DELETE\n  group: invoices\n  description: To access invoices related APIs (DELETE)\n- name: ZohoInvoice.customerpayments.Create\n  group: customerpayments\n  description: To access customer payments related APIs (Create)\n- name: ZohoInvoice.customerpayments.UPDATE\n  group: customerpayments\n  description: To access customer payments related APIs (UPDATE)\n- name: ZohoInvoice.customerpayments.READ\n  group: customerpayments\n  description: To access customer payments related APIs (READ)\n- name: ZohoInvoice.customerpayments.DELETE\n  group: customerpayments\n  description: To access customer payments related APIs (DELETE)\n- name: ZohoInvoice.creditnotes.Create\n  group: creditnotes\n  description: creditnotes related APIs (Create)\n- name: ZohoInvoice.creditnotes.UPDATE\n  group: creditnotes\n  description: creditnotes related APIs\
  \ (UPDATE)\n- name: ZohoInvoice.creditnotes.READ\n  group: creditnotes\n  description: creditnotes related APIs (READ)\n- name: ZohoInvoice.creditnotes.DELETE\n  group: creditnotes\n  description: creditnotes related APIs (DELETE)\n- name: ZohoInvoice.projects.Create\n  group: projects\n  description: projects related APIs (Create)\n- name: ZohoInvoice.projects.UPDATE\n  group: projects\n  description: projects related APIs (UPDATE)\n- name: ZohoInvoice.projects.READ\n  group: projects\n  description: projects related APIs (READ)\n- name: ZohoInvoice.projects.DELETE\n  group: projects\n  description: projects related APIs (DELETE)\n- name: ZohoInvoice.expenses.Create\n  group: expenses\n  description: expenses related APIs (Create)\n- name: ZohoInvoice.expenses.UPDATE\n  group: expenses\n  description: expenses related APIs (UPDATE)\n- name: ZohoInvoice.expenses.READ\n  group: expenses\n  description: expenses related APIs (READ)\n- name: ZohoInvoice.expenses.DELETE\n  group: expenses\n\
  \  description: expenses related APIs (DELETE)\n- name: ZohoInvoice.fullaccess.all\n  group: fullaccess\n  description: Full access to all Zoho Invoice APIs\n"
source_yaml_url: https://artifacts.apis.io/zoho-invoice/scopes/zoho-invoice-scopes.yml
summary_line: 33 scopes
tags:
- Invoicing
- Accounting
- Small Business
- Billing
- Expense Tracking
- Software-as-a-Service
token_bound: false
token_urls: []
---
