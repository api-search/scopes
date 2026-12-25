---
api_specs:
- filename: spiff-com-authentication-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Authentication API
  slug: spiff-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-authentication-api-openapi.yml
- filename: spiff-com-connector-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Connector API
  slug: spiff-com-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-connector-api-openapi.yml
- filename: spiff-com-exports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Exports API
  slug: spiff-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-exports-api-openapi.yml
- filename: spiff-com-imports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Imports API
  slug: spiff-com-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-imports-api-openapi.yml
- filename: spiff-com-mapping-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Mapping API
  slug: spiff-com-mapping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-mapping-api-openapi.yml
- filename: spiff-com-objects-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Objects API
  slug: spiff-com-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-objects-api-openapi.yml
- filename: spiff-com-reports-api-openapi.yml
  format: yaml
  label: Salesforce Spiff Reports API
  slug: spiff-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spiff-com/openapi/spiff-com-reports-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developer.salesforce.com/docs/sales/spiff/guide/reporting-api-get-started.html
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Salesforce Spiff Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares http bearer, not an oauth2 securityScheme; scopes are documented in the guides and the bearerAuth descriptions.
oauth_evidence: true
overview: 'Salesforce Spiff publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Salesforce Spiff API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Salesforce Spiff
provider_slug: spiff-com
schemes: []
scope_count: 2
scope_names:
- reportingApi.CustomReportExport
- salApi.SystemActivityLogExport
scopes:
- description: Required by the Spiff Reporting API bearer token (custom report export). Created by selecting the Custom Reports Export application scope in API Access Management.
  flows: []
  scope: reportingApi.CustomReportExport
- description: 'Required for the System Activity Log Export API; passed as scope= on the client-credentials token request. The integration user must also have the System Activity Log: View permission.'
  flows: []
  scope: salApi.SystemActivityLogExport
slug: spiff-com-scopes
source_filename: spiff-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://developer.salesforce.com/docs/sales/spiff/guide/reporting-api-get-started.html\n- https://developer.salesforce.com/docs/sales/spiff/guide/system-activity-log-export-api-get-started.html\ndocs: https://developer.salesforce.com/docs/sales/spiff/guide/reporting-api-get-started.html\nnote: The OpenAPI declares http bearer, not an oauth2 securityScheme; scopes are documented in the guides and the bearerAuth\n  descriptions.\nscopes:\n- name: reportingApi.CustomReportExport\n  description: Required by the Spiff Reporting API bearer token (custom report export). Created by selecting the Custom Reports\n    Export application scope in API Access Management.\n  apis:\n  - Spiff Reporting API\n  source: openapi/spiff-com-reporting-openapi.yml\n- name: salApi.SystemActivityLogExport\n  description: 'Required for the System Activity Log Export API; passed as scope= on the client-credentials token request.\n    The integration\
  \ user must also have the System Activity Log: View permission.'\n  apis:\n  - Spiff System Activity Log Export API\n  source: https://developer.salesforce.com/docs/sales/spiff/guide/system-activity-log-export-api-get-started.html\ndocs_additional:\n- https://developer.salesforce.com/docs/sales/spiff/guide/system-activity-log-export-api-get-started.html\n"
source_yaml_url: https://artifacts.apis.io/spiff-com/scopes/spiff-com-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Incentive Compensation Management
- Sales Commissions
- Sales Performance Management
- Revenue Operations
- Salesforce
- Sales Cloud
- Webhooks
token_bound: false
token_urls: []
---
