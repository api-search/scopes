---
api_specs:
- filename: google-cloud-error-reporting-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Error Reporting Cloud Error Reporting Projects API
  slug: google-cloud-error-reporting-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-error-reporting/openapi/google-cloud-error-reporting-projects-api-openapi.yml
- filename: google-cloud-error-reporting-v1beta1-api-openapi.yml
  format: yaml
  label: Google Cloud Error Reporting V1beta1 API
  slug: google-cloud-error-reporting-v1beta1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-cloud-error-reporting/openapi/google-cloud-error-reporting-v1beta1-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: https://docs.cloud.google.com/error-reporting/docs/iam
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Google Cloud Error Reporting Scopes
name_suffix: OAuth Scopes
note: The only OAuth scope is cloud-platform; fine-grained authorization is through IAM permissions and roles, documented on the Error Reporting IAM page (all roles marked Beta).
oauth_evidence: true
overview: 'Google Cloud Error Reporting publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Cloud Error Reporting API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Cloud Error Reporting
provider_slug: google-cloud-error-reporting
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/google-cloud-error-reporting-projects-api-openapi.yml
scope_count: 1
scope_names:
- https://www.googleapis.com/auth/cloud-platform
scopes:
- description: See, edit, configure, and delete your Google Cloud data and see the email address for your Google Account.
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-platform
slug: google-cloud-error-reporting-scopes
source_filename: google-cloud-error-reporting-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.cloud.google.com/error-reporting/docs/iam\nschemes:\n- name: oauth2\n  source: openapi/google-cloud-error-reporting-projects-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\nscopes:\n- scope: https://www.googleapis.com/auth/cloud-platform\n  description: See, edit, configure, and delete your Google Cloud data and see the email address for your Google Account.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/google-cloud-error-reporting-projects-api-openapi.yml\nderived_from: openapi/google-cloud-error-reporting-projects-api-openapi.yml\ndocs: https://docs.cloud.google.com/error-reporting/docs/iam\nnote: The only OAuth scope is cloud-platform; fine-grained authorization is through IAM permissions and roles, documented on the Error Reporting IAM page (all roles marked Beta).\niam_roles:\n\
  - role: roles/errorreporting.admin\n  title: Error Reporting Admin\n  description: Provides full access to Error Reporting data.\n- role: roles/errorreporting.user\n  title: Error Reporting User\n  description: Provides the permissions to read and write Error Reporting data, except for sending new error events.\n- role: roles/errorreporting.viewer\n  title: Error Reporting Viewer\n  description: Provides read-only access to Error Reporting data.\n- role: roles/errorreporting.writer\n  title: Error Reporting Writer\n  description: Provides the permissions to send error events to Error Reporting.\nmethod_permissions:\n- method: deleteEvents\n  operationId: clouderrorreporting.projects.deleteEvents\n  permissions:\n  - errorreporting.errorEvents.delete\n- method: events.list\n  operationId: clouderrorreporting.projects.events.list\n  permissions:\n  - errorreporting.errorEvents.list\n- method: events.report\n  operationId: clouderrorreporting.projects.events.report\n  permissions:\n  - errorreporting.errorEvents.create\n\
  - method: groupStats.list\n  operationId: clouderrorreporting.projects.groupStats.list\n  permissions:\n  - errorreporting.groups.list\n- method: groups.get\n  operationId: clouderrorreporting.projects.groups.get\n  permissions:\n  - errorreporting.groupMetadata.get\n- method: groups.update\n  operationId: clouderrorreporting.projects.groups.update\n  permissions:\n  - errorreporting.groupMetadata.update\n  - errorreporting.applications.list\n"
source_yaml_url: https://artifacts.apis.io/google-cloud-error-reporting/scopes/google-cloud-error-reporting-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Debugging
- Developer Tools
- Error Reporting
- Errors
- Exceptions
- Google Cloud
- Observability
- Reliability
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
