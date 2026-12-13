---
api_specs:
- filename: microsoft-azure-notification-hubs-hubs-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Hubs API
  slug: microsoft-azure-notification-hubs-hubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-hubs-api-openapi.yml
- filename: microsoft-azure-notification-hubs-namespaces-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Namespaces API
  slug: microsoft-azure-notification-hubs-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-namespaces-api-openapi.yml
- filename: microsoft-azure-notification-hubs-operations-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Operations API
  slug: microsoft-azure-notification-hubs-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-operations-api-openapi.yml
- filename: microsoft-azure-notification-hubs-private-link-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Private Link API
  slug: microsoft-azure-notification-hubs-private-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-private-link-api-openapi.yml
- filename: microsoft-azure-notification-hubs-installations-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Installations API
  slug: microsoft-azure-notification-hubs-installations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-installations-api-openapi.yml
- filename: microsoft-azure-notification-hubs-notifications-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Notifications API
  slug: microsoft-azure-notification-hubs-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-notifications-api-openapi.yml
- filename: microsoft-azure-notification-hubs-registrations-api-openapi.yml
  format: yaml
  label: Azure Notification Hubs Registrations API
  slug: microsoft-azure-notification-hubs-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-notification-hubs/openapi/microsoft-azure-notification-hubs-registrations-api-openapi.yml
authorization_urls:
- https://login.microsoftonline.com/common/oauth2/authorize
description: ''
docs: ''
flows:
- implicit
kind: oauth-scopes
layout: scope
method: derived
name: Azure Notification Hubs Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Azure Notification Hubs publishes 1 OAuth 2.0 scope via the implicit flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Azure Notification Hubs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Azure Notification Hubs
provider_slug: microsoft-azure-notification-hubs
schemes:
- description: Azure Active Directory OAuth2 Flow
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/microsoft-azure-notification-hubs-resource-manager-openapi.yml
scope_count: 1
scope_names:
- user_impersonation
scopes:
- description: impersonate your user account
  flows:
  - implicit
  scope: user_impersonation
slug: microsoft-azure-notification-hubs-scopes
source_filename: microsoft-azure-notification-hubs-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: derived\nsource: openapi/microsoft-azure-notification-hubs-resource-manager-openapi.yml\nschemes:\n- name: azure_auth\n  source: openapi/microsoft-azure-notification-hubs-resource-manager-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow\nscopes:\n- scope: user_impersonation\n  description: impersonate your user account\n  flows:\n  - implicit\n  sources:\n  - openapi/microsoft-azure-notification-hubs-resource-manager-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-notification-hubs/scopes/microsoft-azure-notification-hubs-scopes.yml
summary_line: 1 scope · implicit
tags:
- Cross-Platform
- Messaging
- Mobile
- Notification
- Push Notifications
token_bound: false
token_urls: []
---
