---
api_specs:
- filename: microsoft-defender-for-cloud-datascanners-api-openapi.yml
  format: yaml
  label: Microsoft Defender for Cloud Data Scanners API
  slug: microsoft-defender-for-cloud-datascanners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-defender-for-cloud/openapi/microsoft-defender-for-cloud-datascanners-api-openapi.yml
- filename: microsoft-defender-for-cloud-alerts-api-openapi.yml
  format: yaml
  label: Microsoft Defender for Cloud Alerts API
  slug: microsoft-defender-for-cloud-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-defender-for-cloud/openapi/microsoft-defender-for-cloud-alerts-api-openapi.yml
- filename: microsoft-defender-for-cloud-assessments-api-openapi.yml
  format: yaml
  label: Microsoft Defender for Cloud Assessments API
  slug: microsoft-defender-for-cloud-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-defender-for-cloud/openapi/microsoft-defender-for-cloud-assessments-api-openapi.yml
- filename: microsoft-defender-for-cloud-pricings-api-openapi.yml
  format: yaml
  label: Microsoft Defender for Cloud Pricings API
  slug: microsoft-defender-for-cloud-pricings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-defender-for-cloud/openapi/microsoft-defender-for-cloud-pricings-api-openapi.yml
- filename: microsoft-defender-for-cloud-securescores-api-openapi.yml
  format: yaml
  label: Microsoft Defender for Cloud Secure Scores API
  slug: microsoft-defender-for-cloud-securescores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-defender-for-cloud/openapi/microsoft-defender-for-cloud-securescores-api-openapi.yml
authorization_urls:
- https://login.microsoftonline.com/common/oauth2/authorize
description: ''
docs: ''
flows:
- implicit
kind: oauth-scopes
layout: scope
method: derived
name: Microsoft Defender for Cloud Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Microsoft Defender for Cloud publishes 1 OAuth 2.0 scope via the implicit flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Microsoft Defender for Cloud API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Microsoft Defender for Cloud
provider_slug: microsoft-defender-for-cloud
schemes:
- description: Azure Active Directory OAuth 2.0
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/microsoft-defender-for-cloud-openapi.yml
scope_count: 1
scope_names:
- user_impersonation
scopes:
- description: impersonate your user account
  flows:
  - implicit
  scope: user_impersonation
slug: microsoft-defender-for-cloud-scopes
source_filename: microsoft-defender-for-cloud-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/microsoft-defender-for-cloud-openapi.yml\nschemes:\n- name: azure_auth\n  source: openapi/microsoft-defender-for-cloud-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth 2.0\nscopes:\n- scope: user_impersonation\n  description: impersonate your user account\n  flows:\n  - implicit\n  sources:\n  - openapi/microsoft-defender-for-cloud-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-defender-for-cloud/scopes/microsoft-defender-for-cloud-scopes.yml
summary_line: 1 scope · implicit
tags:
- Cloud Security
- CSPM
- CWPP
- CNAPP
- Threat Protection
- Compliance
- Vulnerability Management
- Microsoft Azure
token_bound: false
token_urls: []
---
