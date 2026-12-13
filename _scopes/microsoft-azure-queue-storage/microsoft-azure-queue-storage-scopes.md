---
api_specs:
- filename: microsoft-azure-queue-storage-azure-queue-storage-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Azure Queue Storage API
  slug: microsoft-azure-queue-storage-azure-queue-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-azure-queue-storage-api-openapi.yml
- filename: microsoft-azure-queue-storage-messages-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Messages API
  slug: microsoft-azure-queue-storage-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-messages-api-openapi.yml
- filename: microsoft-azure-queue-storage-message-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Message API
  slug: microsoft-azure-queue-storage-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-message-api-openapi.yml
- filename: microsoft-azure-queue-storage-messageid-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Message ID API
  slug: microsoft-azure-queue-storage-messageid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-messageid-api-openapi.yml
- filename: microsoft-azure-queue-storage-queue-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Queue API
  slug: microsoft-azure-queue-storage-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-queue-api-openapi.yml
- filename: microsoft-azure-queue-storage-queues-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Queues API
  slug: microsoft-azure-queue-storage-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-queues-api-openapi.yml
- filename: microsoft-azure-queue-storage-service-api-openapi.yml
  format: yaml
  label: Azure Queue Storage Service API
  slug: microsoft-azure-queue-storage-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-queue-storage/openapi/microsoft-azure-queue-storage-service-api-openapi.yml
authorization_urls:
- https://login.microsoftonline.com/common/oauth2/authorize
description: ''
docs: ''
flows:
- implicit
kind: oauth-scopes
layout: scope
method: derived
name: Azure Queue Storage Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Azure Queue Storage publishes 1 OAuth 2.0 scope via the implicit flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Azure Queue Storage API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Azure Queue Storage
provider_slug: microsoft-azure-queue-storage
schemes:
- flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: OAuth2Auth
  source: openapi/microsoft-azure-queue-storage-azure-queue-storage-api-openapi.yml
- flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: OAuth2Auth
  source: openapi/microsoft-azure-queue-storage-messages-api-openapi.yml
scope_count: 1
scope_names:
- https://storage.azure.com/.default
scopes:
- description: ''
  flows:
  - implicit
  scope: https://storage.azure.com/.default
slug: microsoft-azure-queue-storage-scopes
source_filename: microsoft-azure-queue-storage-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: derived\nsource: openapi/microsoft-azure-queue-storage-azure-queue-storage-api-openapi.yml, openapi/microsoft-azure-queue-storage-messages-api-openapi.yml\nschemes:\n- name: OAuth2Auth\n  source: openapi/microsoft-azure-queue-storage-azure-queue-storage-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n- name: OAuth2Auth\n  source: openapi/microsoft-azure-queue-storage-messages-api-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\nscopes:\n- scope: https://storage.azure.com/.default\n  flows:\n  - implicit\n  sources:\n  - openapi/microsoft-azure-queue-storage-azure-queue-storage-api-openapi.yml\n  - openapi/microsoft-azure-queue-storage-messages-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-queue-storage/scopes/microsoft-azure-queue-storage-scopes.yml
summary_line: 1 scope · implicit
tags:
- Asynchronous Processing
- Cloud Storage
- Messaging
- Queues
- Storage
token_bound: false
token_urls: []
---
