---
api_specs:
- filename: microsoft-azure-bastion-bastionhosts-api-openapi.yml
  format: yaml
  label: Azure Bastion Bastion Hosts API
  slug: microsoft-azure-bastion-bastionhosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-bastionhosts-api-openapi.yml
- filename: microsoft-azure-bastion-bastionshareablelink-api-openapi.yml
  format: yaml
  label: Azure Bastion Bastion Shareable Link API
  slug: microsoft-azure-bastion-bastionshareablelink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-bastionshareablelink-api-openapi.yml
- filename: microsoft-azure-bastion-bastion-hosts-api-openapi.yml
  format: yaml
  label: Azure Bastion Bastion Hosts API
  slug: microsoft-azure-bastion-bastion-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-bastion-hosts-api-openapi.yml
- filename: microsoft-azure-bastion-operations-api-openapi.yml
  format: yaml
  label: Azure Bastion Operations API
  slug: microsoft-azure-bastion-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-bastion/openapi/microsoft-azure-bastion-operations-api-openapi.yml
authorization_urls:
- https://login.microsoftonline.com/common/oauth2/authorize
description: ''
docs: ''
flows:
- implicit
kind: oauth-scopes
layout: scope
method: derived
name: Azure Bastion Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Azure Bastion publishes 1 OAuth 2.0 scope via the implicit flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Azure Bastion API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Azure Bastion
provider_slug: microsoft-azure-bastion
schemes:
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/microsoft-azure-bastion-openapi.yml
scope_count: 1
scope_names:
- user_impersonation
scopes:
- description: Impersonate your user account
  flows:
  - implicit
  scope: user_impersonation
slug: microsoft-azure-bastion-scopes
source_filename: microsoft-azure-bastion-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/microsoft-azure-bastion-openapi.yml\nschemes:\n- name: azure_auth\n  source: openapi/microsoft-azure-bastion-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow.\nscopes:\n- scope: user_impersonation\n  description: Impersonate your user account\n  flows:\n  - implicit\n  sources:\n  - openapi/microsoft-azure-bastion-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-bastion/scopes/microsoft-azure-bastion-scopes.yml
summary_line: 1 scope · implicit
tags:
- Bastion
- RDP
- Remote Access
- Secure Access
- SSH
token_bound: false
token_urls: []
---
