---
api_specs:
- filename: microsoft-azure-firewall-firewallpolicies-api-openapi.yml
  format: yaml
  label: Azure Firewall Firewall Policies API
  slug: microsoft-azure-firewall-firewallpolicies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-firewallpolicies-api-openapi.yml
- filename: microsoft-azure-firewall-firewallpolicykubeselectorgroups-api-openapi.yml
  format: yaml
  label: Azure Firewall Firewall Policy Kube Selector Groups API
  slug: microsoft-azure-firewall-firewallpolicykubeselectorgroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-firewallpolicykubeselectorgroups-api-openapi.yml
- filename: microsoft-azure-firewall-firewallpolicyrulecollectiongroups-api-openapi.yml
  format: yaml
  label: Azure Firewall Firewall Policy Rule Collection Groups API
  slug: microsoft-azure-firewall-firewallpolicyrulecollectiongroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-firewallpolicyrulecollectiongroups-api-openapi.yml
- filename: microsoft-azure-firewall-subscriptions-api-openapi.yml
  format: yaml
  label: Azure Firewall Subscriptions API
  slug: microsoft-azure-firewall-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-subscriptions-api-openapi.yml
- filename: microsoft-azure-firewall-firewalls-api-openapi.yml
  format: yaml
  label: Azure Firewall Firewalls API
  slug: microsoft-azure-firewall-firewalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-firewalls-api-openapi.yml
- filename: microsoft-azure-firewall-operations-api-openapi.yml
  format: yaml
  label: Azure Firewall Operations API
  slug: microsoft-azure-firewall-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-firewall/openapi/microsoft-azure-firewall-operations-api-openapi.yml
authorization_urls:
- https://login.microsoftonline.com/common/oauth2/authorize
description: ''
docs: ''
flows:
- implicit
kind: oauth-scopes
layout: scope
method: derived
name: Azure Firewall Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Azure Firewall publishes 1 OAuth 2.0 scope via the implicit flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Azure Firewall API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Azure Firewall
provider_slug: microsoft-azure-firewall
schemes:
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/microsoft-azure-firewall-openapi.yml
scope_count: 1
scope_names:
- user_impersonation
scopes:
- description: Impersonate your user account
  flows:
  - implicit
  scope: user_impersonation
slug: microsoft-azure-firewall-scopes
source_filename: microsoft-azure-firewall-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/microsoft-azure-firewall-openapi.yml\nschemes:\n- name: azure_auth\n  source: openapi/microsoft-azure-firewall-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow.\nscopes:\n- scope: user_impersonation\n  description: Impersonate your user account\n  flows:\n  - implicit\n  sources:\n  - openapi/microsoft-azure-firewall-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-firewall/scopes/microsoft-azure-firewall-scopes.yml
summary_line: 1 scope · implicit
tags:
- Cloud Security
- Firewall
- Network Security
- Threat Protection
token_bound: false
token_urls: []
---
