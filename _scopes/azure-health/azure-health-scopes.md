---
api_specs:
- filename: azure-health-collection-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services Collection API
  slug: azure-health-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-collection-api-openapi.yml
- filename: azure-health-dicomservices-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services DicomServices API
  slug: azure-health-dicomservices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-dicomservices-api-openapi.yml
- filename: azure-health-fhirservices-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services FhirServices API
  slug: azure-health-fhirservices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-fhirservices-api-openapi.yml
- filename: azure-health-iotconnectors-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services IotConnectors API
  slug: azure-health-iotconnectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-iotconnectors-api-openapi.yml
- filename: azure-health-privatelinkresources-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services PrivateLinkResources API
  slug: azure-health-privatelinkresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-privatelinkresources-api-openapi.yml
- filename: azure-health-proxy-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services Proxy API
  slug: azure-health-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-proxy-api-openapi.yml
- filename: azure-health-resource-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services Resource API
  slug: azure-health-resource-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-resource-api-openapi.yml
- filename: azure-health-workspaceprivateendpointconnections-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services WorkspacePrivateEndpointConnections API
  slug: azure-health-workspaceprivateendpointconnections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-workspaceprivateendpointconnections-api-openapi.yml
- filename: azure-health-workspaceprivatelinkresources-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services WorkspacePrivateLinkResources API
  slug: azure-health-workspaceprivatelinkresources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-workspaceprivatelinkresources-api-openapi.yml
- filename: azure-health-workspaces-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services Workspaces API
  slug: azure-health-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-workspaces-api-openapi.yml
- filename: azure-health-private-endpoint-connections-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services Private Endpoint Connections API
  slug: azure-health-private-endpoint-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-private-endpoint-connections-api-openapi.yml
- filename: azure-health-deid-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services Deid API
  slug: azure-health-deid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-deid-api-openapi.yml
- filename: azure-health-jobs-api-openapi.yml
  format: yaml
  label: Microsoft Azure Health Data Services Jobs API
  slug: azure-health-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/azure-health/openapi/azure-health-jobs-api-openapi.yml
authorization_urls:
- https://login.microsoftonline.com/common/oauth2/authorize
- https://login.microsoftonline.com/common/oauth2/v2.0/authorize
description: ''
docs: ''
flows:
- implicit
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Microsoft Azure Health Data Services Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Microsoft Azure Health Data Services publishes 2 OAuth 2.0 scopes via the implicit and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Microsoft Azure Health Data Services API on a user''s behalf.


  Tokens are issued from https://login.microsoftonline.com/common/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Microsoft Azure Health Data Services
provider_slug: azure-health
schemes:
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-collection-api-openapi.yml
- description: The Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/v2.0/authorize
    flow: authorizationCode
    tokenUrl: https://login.microsoftonline.com/common/oauth2/token
  name: AadToken
  source: openapi/_superseded/azure-health-deid-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-dicomservices-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-fhirservices-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-iotconnectors-api-openapi.yml
- description: The Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/v2.0/authorize
    flow: authorizationCode
    tokenUrl: https://login.microsoftonline.com/common/oauth2/token
  name: AadToken
  source: openapi/_superseded/azure-health-jobs-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-private-endpoint-connections-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-privatelinkresources-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-proxy-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-resource-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-workspaceprivateendpointconnections-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-workspaceprivatelinkresources-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/_superseded/azure-health-workspaces-api-openapi.yml
scope_count: 2
scope_names:
- https://deid.azure.com/.default
- user_impersonation
scopes:
- description: ''
  flows:
  - authorizationCode
  scope: https://deid.azure.com/.default
- description: impersonate your user account
  flows:
  - implicit
  scope: user_impersonation
slug: azure-health-scopes
source_filename: azure-health-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-05'\nmethod: derived\nsource: openapi/_superseded/azure-health-collection-api-openapi.yml, openapi/_superseded/azure-health-deid-api-openapi.yml,\n  openapi/_superseded/azure-health-dicomservices-api-openapi.yml, openapi/_superseded/azure-health-fhirservices-api-openapi.yml,\n  openapi/_superseded/azure-health-iotconnectors-api-openapi.yml, openapi/_superseded/azure-health-jobs-api-openapi.yml,\n  openapi/_superseded/azure-health-private-endpoint-connections-api-openapi.yml, openapi/_superseded/azure-health-privatelinkresources-api-openapi.yml,\n  openapi/_superseded/azure-health-proxy-api-openapi.yml, openapi/_superseded/azure-health-resource-api-openapi.yml,\n  openapi/_superseded/azure-health-workspaceprivateendpointconnections-api-openapi.yml, openapi/_superseded/azure-health-workspaceprivatelinkresources-api-openapi.yml,\n  openapi/_superseded/azure-health-workspaces-api-openapi.yml\nschemes:\n- name: azure_auth\n  source: openapi/_superseded/azure-health-collection-api-openapi.yml\n\
  \  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\n- name: AadToken\n  source: openapi/_superseded/azure-health-deid-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/v2.0/authorize\n    tokenUrl: https://login.microsoftonline.com/common/oauth2/token\n  description: The Azure Active Directory OAuth2 Flow\n- name: azure_auth\n  source: openapi/_superseded/azure-health-dicomservices-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\n- name: azure_auth\n  source: openapi/_superseded/azure-health-fhirservices-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2\
  \ Flow\n- name: azure_auth\n  source: openapi/_superseded/azure-health-iotconnectors-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\n- name: AadToken\n  source: openapi/_superseded/azure-health-jobs-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/v2.0/authorize\n    tokenUrl: https://login.microsoftonline.com/common/oauth2/token\n  description: The Azure Active Directory OAuth2 Flow\n- name: azure_auth\n  source: openapi/_superseded/azure-health-private-endpoint-connections-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\n- name: azure_auth\n  source: openapi/_superseded/azure-health-privatelinkresources-api-openapi.yml\n  flows:\n  - flow: implicit\n \
  \   authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\n- name: azure_auth\n  source: openapi/_superseded/azure-health-proxy-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\n- name: azure_auth\n  source: openapi/_superseded/azure-health-resource-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\n- name: azure_auth\n  source: openapi/_superseded/azure-health-workspaceprivateendpointconnections-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\n- name: azure_auth\n  source: openapi/_superseded/azure-health-workspaceprivatelinkresources-api-openapi.yml\n\
  \  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\n- name: azure_auth\n  source: openapi/_superseded/azure-health-workspaces-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\nscopes:\n- scope: https://deid.azure.com/.default\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/_superseded/azure-health-deid-api-openapi.yml\n  - openapi/_superseded/azure-health-jobs-api-openapi.yml\n- scope: user_impersonation\n  description: impersonate your user account\n  flows:\n  - implicit\n  sources:\n  - openapi/_superseded/azure-health-collection-api-openapi.yml\n  - openapi/_superseded/azure-health-dicomservices-api-openapi.yml\n  - openapi/_superseded/azure-health-fhirservices-api-openapi.yml\n  - openapi/_superseded/azure-health-iotconnectors-api-openapi.yml\n\
  \  - openapi/_superseded/azure-health-private-endpoint-connections-api-openapi.yml\n  - openapi/_superseded/azure-health-privatelinkresources-api-openapi.yml\n  - openapi/_superseded/azure-health-proxy-api-openapi.yml\n  - openapi/_superseded/azure-health-resource-api-openapi.yml\n  - openapi/_superseded/azure-health-workspaceprivateendpointconnections-api-openapi.yml\n  - openapi/_superseded/azure-health-workspaceprivatelinkresources-api-openapi.yml\n  - openapi/_superseded/azure-health-workspaces-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/azure-health/scopes/azure-health-scopes.yml
summary_line: 2 scopes · implicit/authorizationCode
tags:
- Healthcare
- FHIR
- DICOM
- IoMT
- Health Data
- HIPAA
- HITRUST
- Cloud
- Microsoft Azure
- Microsoft
token_bound: false
token_urls:
- https://login.microsoftonline.com/common/oauth2/token
---
