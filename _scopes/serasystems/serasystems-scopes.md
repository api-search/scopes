---
api_specs:
- filename: serasystems-appointments-api-openapi.yml
  format: yaml
  label: Sera Systems Appointments API
  slug: serasystems-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-appointments-api-openapi.yml
- filename: serasystems-availability-api-openapi.yml
  format: yaml
  label: Sera Systems Availability API
  slug: serasystems-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-availability-api-openapi.yml
- filename: serasystems-calls-api-openapi.yml
  format: yaml
  label: Sera Systems Calls API
  slug: serasystems-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-calls-api-openapi.yml
- filename: serasystems-crew-members-api-openapi.yml
  format: yaml
  label: Sera Systems Crew members API
  slug: serasystems-crew-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-crew-members-api-openapi.yml
- filename: serasystems-customers-api-openapi.yml
  format: yaml
  label: Sera Systems Customers API
  slug: serasystems-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-customers-api-openapi.yml
- filename: serasystems-deletions-api-openapi.yml
  format: yaml
  label: Sera Systems Deletions API
  slug: serasystems-deletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-deletions-api-openapi.yml
- filename: serasystems-departments-api-openapi.yml
  format: yaml
  label: Sera Systems Departments API
  slug: serasystems-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-departments-api-openapi.yml
- filename: serasystems-invoices-api-openapi.yml
  format: yaml
  label: Sera Systems Invoices API
  slug: serasystems-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-invoices-api-openapi.yml
- filename: serasystems-jobs-api-openapi.yml
  format: yaml
  label: Sera Systems Jobs API
  slug: serasystems-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-jobs-api-openapi.yml
- filename: serasystems-leads-api-openapi.yml
  format: yaml
  label: Sera Systems Leads API
  slug: serasystems-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-leads-api-openapi.yml
- filename: serasystems-membership-benefits-api-openapi.yml
  format: yaml
  label: Sera Systems Membership benefits API
  slug: serasystems-membership-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-membership-benefits-api-openapi.yml
- filename: serasystems-membership-plans-api-openapi.yml
  format: yaml
  label: Sera Systems Membership plans API
  slug: serasystems-membership-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-membership-plans-api-openapi.yml
- filename: serasystems-memberships-api-openapi.yml
  format: yaml
  label: Sera Systems Memberships API
  slug: serasystems-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-memberships-api-openapi.yml
- filename: serasystems-opportunities-api-openapi.yml
  format: yaml
  label: Sera Systems Opportunities API
  slug: serasystems-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-opportunities-api-openapi.yml
- filename: serasystems-payments-api-openapi.yml
  format: yaml
  label: Sera Systems Payments API
  slug: serasystems-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-payments-api-openapi.yml
- filename: serasystems-quotes-api-openapi.yml
  format: yaml
  label: Sera Systems Quotes API
  slug: serasystems-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-quotes-api-openapi.yml
- filename: serasystems-service-categories-api-openapi.yml
  format: yaml
  label: Sera Systems Service categories API
  slug: serasystems-service-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-service-categories-api-openapi.yml
- filename: serasystems-tasks-api-openapi.yml
  format: yaml
  label: Sera Systems Tasks API
  slug: serasystems-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-tasks-api-openapi.yml
- filename: serasystems-technicians-api-openapi.yml
  format: yaml
  label: Sera Systems Technicians API
  slug: serasystems-technicians-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-technicians-api-openapi.yml
- filename: serasystems-warranty-plans-api-openapi.yml
  format: yaml
  label: Sera Systems Warranty plans API
  slug: serasystems-warranty-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-warranty-plans-api-openapi.yml
authorization_urls: []
description: ''
docs: https://api.sera.tech/developers/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Sera Systems Scopes
name_suffix: OAuth Scopes
note: These are API-key scopes chosen when a key is created on the API access page, not OAuth 2.0 scopes; the API documents no OAuth flow. A write scope reads everything its read scope reads.
oauth_evidence: true
overview: 'Sera Systems publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sera Systems API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sera Systems
provider_slug: serasystems
schemes: []
scope_count: 10
scope_names:
- all.read
- all.write
- work.read
- work.write
- staff.read
- staff.write
- customer_data.read
- customer_data.write
- sales.read
- sales.write
scopes:
- description: Everything the API can read, including what is added later.
  flows: []
  scope: all.read
- description: Everything the API can read and change, including what is added later.
  flows: []
  scope: all.write
- description: 'Scheduling and staffing: jobs, appointments, technicians, crew members, service categories, departments and availability. Leaves out customers’ contact details and money.'
  flows: []
  scope: work.read
- description: Everything Work reads, and adding and changing the work and who does it (appointments and jobs). Leaves out customers’ contact details, money and adding staff accounts.
  flows: []
  scope: work.write
- description: 'Your staff accounts: names, work status, crew and service categories (technicians). Leaves out contact details, pay, jobs and the schedule.'
  flows: []
  scope: staff.read
- description: Everything Staff Accounts reads, and adding staff accounts and changing their name, work status and service categories (technicians). Adding one creates a login to the Sera tech app.
  flows: []
  scope: staff.write
- description: Customers, addresses, customer tags, memberships, membership benefits, membership benefit uses, calls and leads. Leaves out jobs, the schedule, quotes, invoices and payments.
  flows: []
  scope: customer_data.read
- description: Everything Customer Data reads, and adding and changing customers, their contact details and leads.
  flows: []
  scope: customer_data.write
- description: Opportunities, quotes, invoices, payments, membership plans, tasks, task categories and warranty plans. Leaves out customers’ contact details and the schedule.
  flows: []
  scope: sales.read
- description: Everything Sales reads, adding and changing quotes, and recording payments taken outside Sera against an invoice. It never charges a card or bank account.
  flows: []
  scope: sales.write
slug: serasystems-scopes
source_filename: serasystems-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: searched

  source: https://api.sera.tech/developers/authentication

  docs: https://api.sera.tech/developers/authentication

  note: These are API-key scopes chosen when a key is created on the API access page, not OAuth 2.0 scopes; the API documents no OAuth flow. A write scope reads everything its read scope reads.

  scopes:

  - {name: all.read, description: ''Everything the API can read, including what is added later.''}

  - {name: all.write, description: ''Everything the API can read and change, including what is added later.''}

  - {name: work.read, description: ''Scheduling and staffing: jobs, appointments, technicians, crew members, service categories, departments and availability. Leaves out customers’ contact details and money.''}

  - {name: work.write, description: ''Everything Work reads, and adding and changing the work and who does it (appointments and jobs). Leaves out customers’ contact details, money and adding staff accounts.''}

  - {name: staff.read, description: ''Your staff accounts: names, work status, crew and service categories (technicians). Leaves out contact details, pay, jobs and the schedule.''}

  - {name: staff.write, description: ''Everything Staff Accounts reads, and adding staff accounts and changing their name, work status and service categories (technicians). Adding one creates a login to the Sera tech app.''}

  - {name: customer_data.read, description: ''Customers, addresses, customer tags, memberships, membership benefits, membership benefit uses, calls and leads. Leaves out jobs, the schedule, quotes, invoices and payments.''}

  - {name: customer_data.write, description: ''Everything Customer Data reads, and adding and changing customers, their contact details and leads.''}

  - {name: sales.read, description: ''Opportunities, quotes, invoices, payments, membership plans, tasks, task categories and warranty plans. Leaves out customers’ contact details and the schedule.''}

  - {name: sales.write, description: ''Everything Sales reads, adding and changing quotes, and recording payments taken outside Sera against an invoice. It never charges a card or bank account.''}

  '
source_yaml_url: https://artifacts.apis.io/serasystems/scopes/serasystems-scopes.yml
summary_line: 10 scopes
tags:
- Company
- Field Service Management
- Contractors
- HVAC
- Plumbing
- Electrical
- Scheduling
- Home Services
- Software-as-a-Service
token_bound: false
token_urls: []
---
