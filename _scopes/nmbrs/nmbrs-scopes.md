---
api_specs:
- filename: nmbrs-absences-api-openapi.yml
  format: yaml
  label: Nmbrs Absences API
  slug: nmbrs-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-absences-api-openapi.yml
- filename: nmbrs-companies-api-openapi.yml
  format: yaml
  label: Nmbrs Companies API
  slug: nmbrs-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-companies-api-openapi.yml
- filename: nmbrs-employees-api-openapi.yml
  format: yaml
  label: Nmbrs Employees API
  slug: nmbrs-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-employees-api-openapi.yml
- filename: nmbrs-employments-api-openapi.yml
  format: yaml
  label: Nmbrs Employments API
  slug: nmbrs-employments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-employments-api-openapi.yml
- filename: nmbrs-salaries-api-openapi.yml
  format: yaml
  label: Nmbrs Salaries API
  slug: nmbrs-salaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-salaries-api-openapi.yml
- filename: nmbrs-wage-components-api-openapi.yml
  format: yaml
  label: Nmbrs Wage Components API
  slug: nmbrs-wage-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-wage-components-api-openapi.yml
- filename: nmbrs-pay-runs-api-openapi.yml
  format: yaml
  label: Nmbrs Pay Runs API
  slug: nmbrs-pay-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nmbrs/openapi/nmbrs-pay-runs-api-openapi.yml
authorization_urls:
- https://identityservice.nmbrs.com/connect/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Nmbrs Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Nmbrs publishes 5 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nmbrs API on a user''s behalf.


  Tokens are issued from https://identityservice.nmbrs.com/connect/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nmbrs
provider_slug: nmbrs
schemes:
- description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.
  flows:
  - authorizationUrl: https://identityservice.nmbrs.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://identityservice.nmbrs.com/connect/token
  name: oauth2
  source: openapi/nmbrs-absences-api-openapi.yml
- description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.
  flows:
  - authorizationUrl: https://identityservice.nmbrs.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://identityservice.nmbrs.com/connect/token
  name: oauth2
  source: openapi/nmbrs-companies-api-openapi.yml
- description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.
  flows:
  - authorizationUrl: https://identityservice.nmbrs.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://identityservice.nmbrs.com/connect/token
  name: oauth2
  source: openapi/nmbrs-employees-api-openapi.yml
- description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.
  flows:
  - authorizationUrl: https://identityservice.nmbrs.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://identityservice.nmbrs.com/connect/token
  name: oauth2
  source: openapi/nmbrs-employments-api-openapi.yml
- description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.
  flows:
  - authorizationUrl: https://identityservice.nmbrs.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://identityservice.nmbrs.com/connect/token
  name: oauth2
  source: openapi/nmbrs-pay-runs-api-openapi.yml
- description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.
  flows:
  - authorizationUrl: https://identityservice.nmbrs.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://identityservice.nmbrs.com/connect/token
  name: oauth2
  source: openapi/nmbrs-salaries-api-openapi.yml
- description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.
  flows:
  - authorizationUrl: https://identityservice.nmbrs.com/connect/authorize
    flow: authorizationCode
    tokenUrl: https://identityservice.nmbrs.com/connect/token
  name: oauth2
  source: openapi/nmbrs-wage-components-api-openapi.yml
scope_count: 5
scope_names:
- employee.employment
- employee.employment.read
- employee.info
- employee.info.read
- employee.payment
scopes:
- description: Read/write employment data
  flows:
  - authorizationCode
  scope: employee.employment
- description: Read employment data
  flows:
  - authorizationCode
  scope: employee.employment.read
- description: Read/write employee personal information
  flows:
  - authorizationCode
  scope: employee.info
- description: Read employee personal information
  flows:
  - authorizationCode
  scope: employee.info.read
- description: Read/write salary and payment data
  flows:
  - authorizationCode
  scope: employee.payment
slug: nmbrs-scopes
source_filename: nmbrs-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/nmbrs-absences-api-openapi.yml, openapi/nmbrs-companies-api-openapi.yml, openapi/nmbrs-employees-api-openapi.yml,\n  openapi/nmbrs-employments-api-openapi.yml, openapi/nmbrs-pay-runs-api-openapi.yml, openapi/nmbrs-salaries-api-openapi.yml,\n  openapi/nmbrs-wage-components-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/nmbrs-absences-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://identityservice.nmbrs.com/connect/authorize\n    tokenUrl: https://identityservice.nmbrs.com/connect/token\n  description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.\n- name: oauth2\n  source: openapi/nmbrs-companies-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://identityservice.nmbrs.com/connect/authorize\n    tokenUrl: https://identityservice.nmbrs.com/connect/token\n  description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.\n\
  - name: oauth2\n  source: openapi/nmbrs-employees-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://identityservice.nmbrs.com/connect/authorize\n    tokenUrl: https://identityservice.nmbrs.com/connect/token\n  description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.\n- name: oauth2\n  source: openapi/nmbrs-employments-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://identityservice.nmbrs.com/connect/authorize\n    tokenUrl: https://identityservice.nmbrs.com/connect/token\n  description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.\n- name: oauth2\n  source: openapi/nmbrs-pay-runs-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://identityservice.nmbrs.com/connect/authorize\n    tokenUrl: https://identityservice.nmbrs.com/connect/token\n  description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.\n- name: oauth2\n  source:\
  \ openapi/nmbrs-salaries-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://identityservice.nmbrs.com/connect/authorize\n    tokenUrl: https://identityservice.nmbrs.com/connect/token\n  description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.\n- name: oauth2\n  source: openapi/nmbrs-wage-components-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://identityservice.nmbrs.com/connect/authorize\n    tokenUrl: https://identityservice.nmbrs.com/connect/token\n  description: OAuth 2.0 Authorization Code flow via identityservice.nmbrs.com.\nscopes:\n- scope: employee.employment\n  description: Read/write employment data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nmbrs-absences-api-openapi.yml\n  - openapi/nmbrs-companies-api-openapi.yml\n  - openapi/nmbrs-employees-api-openapi.yml\n  - openapi/nmbrs-employments-api-openapi.yml\n  - openapi/nmbrs-pay-runs-api-openapi.yml\n  - openapi/nmbrs-salaries-api-openapi.yml\n\
  \  - openapi/nmbrs-wage-components-api-openapi.yml\n- scope: employee.employment.read\n  description: Read employment data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nmbrs-absences-api-openapi.yml\n  - openapi/nmbrs-companies-api-openapi.yml\n  - openapi/nmbrs-employees-api-openapi.yml\n  - openapi/nmbrs-employments-api-openapi.yml\n  - openapi/nmbrs-pay-runs-api-openapi.yml\n  - openapi/nmbrs-salaries-api-openapi.yml\n  - openapi/nmbrs-wage-components-api-openapi.yml\n- scope: employee.info\n  description: Read/write employee personal information\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nmbrs-absences-api-openapi.yml\n  - openapi/nmbrs-companies-api-openapi.yml\n  - openapi/nmbrs-employees-api-openapi.yml\n  - openapi/nmbrs-employments-api-openapi.yml\n  - openapi/nmbrs-pay-runs-api-openapi.yml\n  - openapi/nmbrs-salaries-api-openapi.yml\n  - openapi/nmbrs-wage-components-api-openapi.yml\n- scope: employee.info.read\n  description: Read employee personal\
  \ information\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nmbrs-absences-api-openapi.yml\n  - openapi/nmbrs-companies-api-openapi.yml\n  - openapi/nmbrs-employees-api-openapi.yml\n  - openapi/nmbrs-employments-api-openapi.yml\n  - openapi/nmbrs-pay-runs-api-openapi.yml\n  - openapi/nmbrs-salaries-api-openapi.yml\n  - openapi/nmbrs-wage-components-api-openapi.yml\n- scope: employee.payment\n  description: Read/write salary and payment data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/nmbrs-absences-api-openapi.yml\n  - openapi/nmbrs-companies-api-openapi.yml\n  - openapi/nmbrs-employees-api-openapi.yml\n  - openapi/nmbrs-employments-api-openapi.yml\n  - openapi/nmbrs-pay-runs-api-openapi.yml\n  - openapi/nmbrs-salaries-api-openapi.yml\n  - openapi/nmbrs-wage-components-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/nmbrs/scopes/nmbrs-scopes.yml
summary_line: 5 scopes · authorizationCode
tags:
- Human Resources
- HRIS
- Payroll
- Employee Management
- Absence Management
- Netherlands
- Sweden
- SOAP
- REST
token_bound: false
token_urls:
- https://identityservice.nmbrs.com/connect/token
---
