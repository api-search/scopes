---
api_specs:
- filename: autarc-account-api-openapi.yml
  format: yaml
  label: autarc Account API
  slug: autarc-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-account-api-openapi.yml
- filename: autarc-customer-portal-api-openapi.yml
  format: yaml
  label: autarc Customer Portal API
  slug: autarc-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-customer-portal-api-openapi.yml
- filename: autarc-customers-api-openapi.yml
  format: yaml
  label: autarc Customers API
  slug: autarc-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-customers-api-openapi.yml
- filename: autarc-enquiries-api-openapi.yml
  format: yaml
  label: autarc Enquiries API
  slug: autarc-enquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-enquiries-api-openapi.yml
- filename: autarc-files-api-openapi.yml
  format: yaml
  label: autarc Files API
  slug: autarc-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-files-api-openapi.yml
- filename: autarc-jobs-api-openapi.yml
  format: yaml
  label: autarc Jobs API
  slug: autarc-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-jobs-api-openapi.yml
- filename: autarc-offer-api-openapi.yml
  format: yaml
  label: autarc Offer API
  slug: autarc-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-offer-api-openapi.yml
- filename: autarc-products-api-openapi.yml
  format: yaml
  label: autarc Products API
  slug: autarc-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-products-api-openapi.yml
- filename: autarc-project-stages-api-openapi.yml
  format: yaml
  label: autarc Project Stages API
  slug: autarc-project-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-project-stages-api-openapi.yml
- filename: autarc-projects-api-openapi.yml
  format: yaml
  label: autarc Projects API
  slug: autarc-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-projects-api-openapi.yml
- filename: autarc-pv-plannings-api-openapi.yml
  format: yaml
  label: autarc PV plannings API
  slug: autarc-pv-plannings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-pv-plannings-api-openapi.yml
- filename: autarc-radiators-api-openapi.yml
  format: yaml
  label: autarc Radiators API
  slug: autarc-radiators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-radiators-api-openapi.yml
- filename: autarc-rooms-api-openapi.yml
  format: yaml
  label: autarc Rooms API
  slug: autarc-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-rooms-api-openapi.yml
- filename: autarc-subsidy-applications-api-openapi.yml
  format: yaml
  label: autarc Subsidy Applications API
  slug: autarc-subsidy-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-subsidy-applications-api-openapi.yml
- filename: autarc-tasks-api-openapi.yml
  format: yaml
  label: autarc Tasks API
  slug: autarc-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-tasks-api-openapi.yml
- filename: autarc-team-members-api-openapi.yml
  format: yaml
  label: autarc Team Members API
  slug: autarc-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-team-members-api-openapi.yml
- filename: autarc-teams-api-openapi.yml
  format: yaml
  label: autarc Teams API
  slug: autarc-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-teams-api-openapi.yml
- filename: autarc-time-entries-api-openapi.yml
  format: yaml
  label: autarc Time entries API
  slug: autarc-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-time-entries-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.autarc.energy/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: autarc Scopes
name_suffix: OAuth Scopes
note: Restricted-key permissions follow a <resource>:read / <resource>:write pattern per the docs; only projects:write is named verbatim, so the full resource list is not enumerated here.
oauth_evidence: true
overview: 'autarc publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the autarc API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: autarc
provider_slug: autarc
schemes: []
scope_count: 2
scope_names:
- offline_access
- projects:write
scopes:
- description: Requested in the OAuth 2.0 authorization-code flow (scope=offline_access) to obtain a refresh and access token.
  flows: []
  scope: offline_access
- description: Example permission named in the documented 403 api_key_scope error; restricted API keys carry read or write access per resource (projects, customers, offers, …), and write includes read.
  flows: []
  scope: projects:write
slug: autarc-scopes
source_filename: autarc-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: autarc scopes\ngenerated: '2026-12-09'\nmethod: searched\nsource: https://docs.autarc.energy/openapi.yaml\ndocs: https://docs.autarc.energy/\nscopes:\n- name: offline_access\n  kind: oauth2\n  description: Requested in the OAuth 2.0 authorization-code flow (scope=offline_access) to obtain a refresh and access token.\n- name: projects:write\n  kind: api-key-permission\n  description: Example permission named in the documented 403 api_key_scope error; restricted API keys carry read or write access per resource (projects, customers, offers, …), and write includes read.\nnote: Restricted-key permissions follow a <resource>:read / <resource>:write pattern per the docs; only projects:write is named verbatim, so the full resource list is not enumerated here.\n"
source_yaml_url: https://artifacts.apis.io/autarc/scopes/autarc-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Energy
- Heat Pumps
- Solar
- Construction
- CRM
- Field Service Management
- Webhook
token_bound: false
token_urls: []
---
