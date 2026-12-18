---
api_specs:
- filename: envoy-com-blocklists-api-openapi.yml
  format: yaml
  label: Envoy Blocklists API
  slug: envoy-com-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-blocklists-api-openapi.yml
- filename: envoy-com-companies-api-openapi.yml
  format: yaml
  label: Envoy Companies API
  slug: envoy-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-companies-api-openapi.yml
- filename: envoy-com-deliveries-api-openapi.yml
  format: yaml
  label: Envoy Deliveries API
  slug: envoy-com-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-deliveries-api-openapi.yml
- filename: envoy-com-desks-api-openapi.yml
  format: yaml
  label: Envoy Desks API
  slug: envoy-com-desks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-desks-api-openapi.yml
- filename: envoy-com-devices-api-openapi.yml
  format: yaml
  label: Envoy Devices API
  slug: envoy-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-devices-api-openapi.yml
- filename: envoy-com-employees-api-openapi.yml
  format: yaml
  label: Envoy Employees API
  slug: envoy-com-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-employees-api-openapi.yml
- filename: envoy-com-entries-api-openapi.yml
  format: yaml
  label: Envoy Entries API
  slug: envoy-com-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-entries-api-openapi.yml
- filename: envoy-com-flows-api-openapi.yml
  format: yaml
  label: Envoy Flows API
  slug: envoy-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-flows-api-openapi.yml
- filename: envoy-com-invites-api-openapi.yml
  format: yaml
  label: Envoy Invites API
  slug: envoy-com-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-invites-api-openapi.yml
- filename: envoy-com-locations-api-openapi.yml
  format: yaml
  label: Envoy Locations API
  slug: envoy-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-locations-api-openapi.yml
- filename: envoy-com-recurringinvites-api-openapi.yml
  format: yaml
  label: Envoy Recurring Invites API
  slug: envoy-com-recurringinvites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-recurringinvites-api-openapi.yml
- filename: envoy-com-reservations-api-openapi.yml
  format: yaml
  label: Envoy Reservations API
  slug: envoy-com-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-reservations-api-openapi.yml
- filename: envoy-com-spaces-api-openapi.yml
  format: yaml
  label: Envoy Spaces API
  slug: envoy-com-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-spaces-api-openapi.yml
- filename: envoy-com-work-schedules-api-openapi.yml
  format: yaml
  label: Envoy Work Schedules API
  slug: envoy-com-work-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-work-schedules-api-openapi.yml
authorization_urls:
- /authorize
- https://app.envoy.com/a/auth/v0/authorize
description: ''
docs: https://developers.envoy.com/hub/docs/scopes
flows:
- authorizationCode
- password
kind: oauth-scopes
layout: scope
method: searched
name: Envoy Scopes
name_suffix: OAuth Scopes
note: 'Docs: "Your app must only request the minimum scopes that it needs to function." Scopes are granted in the Dev Dashboard and authorized by the user at install.'
oauth_evidence: true
overview: 'Envoy publishes 34 OAuth 2.0 scopes via the authorizationCode and password flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Envoy API on a user''s behalf.


  Tokens are issued from /token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Envoy
provider_slug: envoy-com
schemes:
- flows:
  - authorizationUrl: /authorize
    flow: authorizationCode
    tokenUrl: /token
  name: oauth2
  source: openapi/envoy-com-core-openapi.yml
- flows:
  - authorizationUrl: https://app.envoy.com/a/auth/v0/authorize
    flow: authorizationCode
    tokenUrl: https://app.envoy.com/a/auth/v0/token
  - flow: password
    tokenUrl: https://app.envoy.com/a/auth/v0/token
  name: oauth
  source: openapi/envoy-com-legacy-visitor-openapi.yml
- flows:
  - authorizationUrl: /authorize
    flow: authorizationCode
    tokenUrl: /token
  name: oauth2
  source: openapi/envoy-com-spaces-openapi.yml
- flows:
  - authorizationUrl: /authorize
    flow: authorizationCode
    tokenUrl: /token
  name: oauth2
  source: openapi/envoy-com-visitors-and-workplace-openapi.yml
scope_count: 34
scope_names:
- Agreements
- Badges
- Companies
- Employees
- Entries
- Flows
- Invites
- Locations
- Sign-in-Fields
- agreements.read
- audit-logs.read
- blacklist-filters.read
- blacklist-filters.write
- companies.read
- deliveries.read
- deliveries.write
- employees.read
- entries.read
- entries.write
- flows.read
- intives.write
- invites.read
- invites.write
- locations.read
- read
- reservations.read
- reservations.write
- sign-in-fields.read
- signed-documents.read
- spaces.read
- spaces.write
- work-schedules.read
- work-schedules.write
- write
scopes:
- description: Documents signed electronically at sign-in
  flows:
  - authorizationCode
  - password
  scope: Agreements
- description: Badge details for visitors/employees
  flows:
  - authorizationCode
  - password
  scope: Badges
- description: Details about the account
  flows:
  - authorizationCode
  - password
  scope: Companies
- description: User records in the employee directory
  flows:
  - authorizationCode
  - password
  scope: Employees
- description: Visitor/employee sign-in details
  flows:
  - authorizationCode
  - password
  scope: Entries
- description: Details about the steps a visitor/employee completed during sign-in
  flows:
  - authorizationCode
  - password
  scope: Flows
- description: Data about email invitations sent to visitors/employees
  flows:
  - authorizationCode
  - password
  scope: Invites
- description: The details about the place where visitors/employees sign-in
  flows:
  - authorizationCode
  - password
  scope: Locations
- description: The form fields completed by visitor/employees
  flows:
  - authorizationCode
  - password
  scope: Sign-in-Fields
- description: read agreements
  flows:
  - authorizationCode
  scope: agreements.read
- description: read audit-logs
  flows:
  - authorizationCode
  scope: audit-logs.read
- description: read blacklist-filters
  flows:
  - authorizationCode
  scope: blacklist-filters.read
- description: write blacklist-filters
  flows:
  - authorizationCode
  scope: blacklist-filters.write
- description: read companies
  flows:
  - authorizationCode
  scope: companies.read
- description: read deliveries
  flows:
  - authorizationCode
  scope: deliveries.read
- description: write deliveries
  flows:
  - authorizationCode
  scope: deliveries.write
- description: read employees
  flows:
  - authorizationCode
  scope: employees.read
- description: read entries
  flows:
  - authorizationCode
  scope: entries.read
- description: ''
  flows: []
  scope: entries.write
- description: read flows
  flows:
  - authorizationCode
  scope: flows.read
- description: ''
  flows: []
  scope: intives.write
- description: read invites
  flows:
  - authorizationCode
  scope: invites.read
- description: ''
  flows: []
  scope: invites.write
- description: read locations
  flows:
  - authorizationCode
  scope: locations.read
- description: ''
  flows: []
  scope: read
- description: read reservations
  flows:
  - authorizationCode
  scope: reservations.read
- description: write reservations
  flows:
  - authorizationCode
  scope: reservations.write
- description: read sign-in-fields
  flows:
  - authorizationCode
  scope: sign-in-fields.read
- description: read signed-documents
  flows:
  - authorizationCode
  scope: signed-documents.read
- description: read spaces
  flows:
  - authorizationCode
  scope: spaces.read
- description: ''
  flows: []
  scope: spaces.write
- description: read work-schedules
  flows:
  - authorizationCode
  scope: work-schedules.read
- description: write work-schedules
  flows:
  - authorizationCode
  scope: work-schedules.write
- description: ''
  flows: []
  scope: write
slug: envoy-com-scopes
source_filename: envoy-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://developers.envoy.com/hub/docs/scopes\nschemes:\n- name: oauth2\n  source: openapi/envoy-com-core-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /authorize\n    tokenUrl: /token\n- name: oauth\n  source: openapi/envoy-com-legacy-visitor-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.envoy.com/a/auth/v0/authorize\n    tokenUrl: https://app.envoy.com/a/auth/v0/token\n  - flow: password\n    tokenUrl: https://app.envoy.com/a/auth/v0/token\n- name: oauth2\n  source: openapi/envoy-com-spaces-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /authorize\n    tokenUrl: /token\n- name: oauth2\n  source: openapi/envoy-com-visitors-and-workplace-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /authorize\n    tokenUrl: /token\nscopes:\n- scope: Agreements\n  description: Documents signed electronically at sign-in\n\
  \  flows:\n  - authorizationCode\n  - password\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\n- scope: Badges\n  description: Badge details for visitors/employees\n  flows:\n  - authorizationCode\n  - password\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\n- scope: Companies\n  description: Details about the account\n  flows:\n  - authorizationCode\n  - password\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\n- scope: Employees\n  description: User records in the employee directory\n  flows:\n  - authorizationCode\n  - password\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\n- scope: Entries\n  description: Visitor/employee sign-in details\n  flows:\n  - authorizationCode\n  - password\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\n- scope: Flows\n  description: Details about the steps a visitor/employee completed during sign-in\n  flows:\n  - authorizationCode\n  - password\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\n\
  - scope: Invites\n  description: Data about email invitations sent to visitors/employees\n  flows:\n  - authorizationCode\n  - password\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\n- scope: Locations\n  description: The details about the place where visitors/employees sign-in\n  flows:\n  - authorizationCode\n  - password\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\n- scope: Sign-in-Fields\n  description: The form fields completed by visitor/employees\n  flows:\n  - authorizationCode\n  - password\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\n- scope: agreements.read\n  description: read agreements\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: audit-logs.read\n  description: read audit-logs\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n\
  - scope: blacklist-filters.read\n  description: read blacklist-filters\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: blacklist-filters.write\n  description: write blacklist-filters\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: companies.read\n  description: read companies\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: deliveries.read\n  description: read deliveries\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: deliveries.write\n  description: write deliveries\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: employees.read\n  description: read employees\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n\
  \  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: entries.read\n  description: read entries\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: entries.write\n  sources:\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: flows.read\n  description: read flows\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: intives.write\n  sources:\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: invites.read\n  description: read invites\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope:\
  \ invites.write\n  sources:\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: locations.read\n  description: read locations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: read\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\n- scope: reservations.read\n  description: read reservations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: reservations.write\n  description: write reservations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: sign-in-fields.read\n  description: read sign-in-fields\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: signed-documents.read\n  description: read signed-documents\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: spaces.read\n  description: read spaces\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: spaces.write\n  sources:\n  - openapi/envoy-com-spaces-openapi.yml\n- scope: work-schedules.read\n  description: read work-schedules\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: work-schedules.write\n  description: write work-schedules\n  flows:\n  - authorizationCode\n  sources:\n\
  \  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- scope: write\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\ndocs: https://developers.envoy.com/hub/docs/scopes\ndocumented_scopes:\n- api: Companies\n  description: Details about the account\n  scopes:\n  - companies.read\n- api: Deliveries\n  description: Packages received and logged at a delivery area\n  scopes:\n  - deliveries.read\n  - deliveries.write\n- api: Employees\n  description: User records in the employee directory\n  scopes:\n  - employees.read\n  - locations.read\n- api: Flows\n  description: Details about the steps a visitor/employee completed during sign-in\n  scopes:\n  - flows.read\n- api: Invites\n  description: Data about email invitations sent to visitors/employees\n  scopes:\n  - invites.read\n  - invites.write\n  - employees.read\n- api: Locations\n  description: The details about the place where visitors/employees sign-in\n  scopes:\n  - locations.read\n- api: Spaces\n  description: Data\
  \ about a desk\n  scopes:\n  - spaces.read\n- api: Recurring Invites\n  description: Data about repeating email invitations sent to visitors/employees\n  scopes:\n  - invites.read\n  - invites.write\n  - employees.read\n- api: Reservations\n  description: Data about a desk booking\n  scopes:\n  - reservations.read\n  - reservations.write\n  - spaces.read\n- api: WorkSchedules\n  description: Represent days that employees have scheduled to work at their office location\n  scopes:\n  - work-schedules.read\n  - work-schedules.write\n  - employees.read\n- api: (token refresh)\n  description: Requested alongside resource scopes to receive a refresh token (docs/getting-an-access-and-refresh, docs/authentication-for-a-public-unlisted-app)\n  scopes:\n  - token.refresh\nnote: 'Docs: \"Your app must only request the minimum scopes that it needs to function.\" Scopes are granted in the Dev Dashboard and authorized by the user at install.'\n"
source_yaml_url: https://artifacts.apis.io/envoy-com/scopes/envoy-com-scopes.yml
summary_line: 34 scopes · authorizationCode/password
tags:
- Company
- Visitor Management
- Workplace Management
- Facilities
- Security
- Webhooks
- Integrations
token_bound: false
token_urls:
- /token
- https://app.envoy.com/a/auth/v0/token
---
