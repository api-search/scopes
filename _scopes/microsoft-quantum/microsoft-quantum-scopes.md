---
api_specs:
- filename: microsoft-quantum-offerings-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Offerings API
  slug: microsoft-quantum-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-offerings-api-openapi.yml
- filename: microsoft-quantum-operations-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Operations API
  slug: microsoft-quantum-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-operations-api-openapi.yml
- filename: microsoft-quantum-subscriptions-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Subscriptions API
  slug: microsoft-quantum-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-subscriptions-api-openapi.yml
- filename: microsoft-quantum-suiteoffers-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum SuiteOffers API
  slug: microsoft-quantum-suiteoffers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-suiteoffers-api-openapi.yml
- filename: microsoft-quantum-workspaces-api-openapi.yml
  format: yaml
  label: Microsoft Azure Quantum Workspaces API
  slug: microsoft-quantum-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-quantum/openapi/microsoft-quantum-workspaces-api-openapi.yml
authorization_urls:
- https://login.microsoftonline.com/common/oauth2/authorize
description: ''
docs: ''
flows:
- implicit
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Microsoft Azure Quantum Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Microsoft Azure Quantum publishes 2 OAuth 2.0 scopes via the implicit and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Microsoft Azure Quantum API on a user''s behalf.


  Tokens are issued from https://login.microsoftonline.com/common/oauth2/v2.0/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Microsoft Azure Quantum
provider_slug: microsoft-quantum
schemes:
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/microsoft-quantum-offerings-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/microsoft-quantum-operations-api-openapi.yml
- description: Azure Entra OAuth2 Authentication
  flows:
  - flow: clientCredentials
    tokenUrl: https://login.microsoftonline.com/common/oauth2/v2.0/token
  name: AzureEntraAuth
  source: openapi/microsoft-quantum-subscriptions-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/microsoft-quantum-suiteoffers-api-openapi.yml
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/microsoft-quantum-workspaces-api-openapi.yml
scope_count: 2
scope_names:
- https://quantum.microsoft.com/.default
- user_impersonation
scopes:
- description: ''
  flows:
  - clientCredentials
  scope: https://quantum.microsoft.com/.default
- description: impersonate your user account
  flows:
  - implicit
  scope: user_impersonation
slug: microsoft-quantum-scopes
source_filename: microsoft-quantum-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-05'\nmethod: derived\nsource: openapi/microsoft-quantum-offerings-api-openapi.yml, openapi/microsoft-quantum-operations-api-openapi.yml,\n  openapi/microsoft-quantum-subscriptions-api-openapi.yml, openapi/microsoft-quantum-suiteoffers-api-openapi.yml,\n  openapi/microsoft-quantum-workspaces-api-openapi.yml\nschemes:\n- name: azure_auth\n  source: openapi/microsoft-quantum-offerings-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow.\n- name: azure_auth\n  source: openapi/microsoft-quantum-operations-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow.\n- name: AzureEntraAuth\n  source: openapi/microsoft-quantum-subscriptions-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://login.microsoftonline.com/common/oauth2/v2.0/token\n\
  \  description: Azure Entra OAuth2 Authentication\n- name: azure_auth\n  source: openapi/microsoft-quantum-suiteoffers-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow.\n- name: azure_auth\n  source: openapi/microsoft-quantum-workspaces-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow.\nscopes:\n- scope: https://quantum.microsoft.com/.default\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/microsoft-quantum-subscriptions-api-openapi.yml\n- scope: user_impersonation\n  description: impersonate your user account\n  flows:\n  - implicit\n  sources:\n  - openapi/microsoft-quantum-offerings-api-openapi.yml\n  - openapi/microsoft-quantum-operations-api-openapi.yml\n  - openapi/microsoft-quantum-suiteoffers-api-openapi.yml\n  - openapi/microsoft-quantum-workspaces-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-quantum/scopes/microsoft-quantum-scopes.yml
summary_line: 2 scopes · implicit/clientCredentials
tags:
- Quantum
- Quantum Computing
- Microsoft Azure
- Microsoft
- Q#
- QDK
- Resource Estimation
- IonQ
- Quantinuum
- Pasqal
- Rigetti
- Hybrid Quantum
- Fault Tolerance
token_bound: false
token_urls:
- https://login.microsoftonline.com/common/oauth2/v2.0/token
---
