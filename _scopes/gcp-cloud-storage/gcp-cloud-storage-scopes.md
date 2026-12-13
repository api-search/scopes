---
api_specs:
- filename: gcp-cloud-storage-anywherecaches-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Anywhere Caches API
  slug: gcp-cloud-storage-anywherecaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-anywherecaches-api-openapi.yml
- filename: gcp-cloud-storage-bucketaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Bucket Access Controls API
  slug: gcp-cloud-storage-bucketaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-bucketaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-buckets-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Buckets API
  slug: gcp-cloud-storage-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-buckets-api-openapi.yml
- filename: gcp-cloud-storage-defaultobjectaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Default Object Access Controls API
  slug: gcp-cloud-storage-defaultobjectaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-defaultobjectaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-folders-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Folders API
  slug: gcp-cloud-storage-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-folders-api-openapi.yml
- filename: gcp-cloud-storage-managedfolders-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Managed Folders API
  slug: gcp-cloud-storage-managedfolders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-managedfolders-api-openapi.yml
- filename: gcp-cloud-storage-notifications-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Notifications API
  slug: gcp-cloud-storage-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-notifications-api-openapi.yml
- filename: gcp-cloud-storage-objectaccesscontrols-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Object Access Controls API
  slug: gcp-cloud-storage-objectaccesscontrols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-objectaccesscontrols-api-openapi.yml
- filename: gcp-cloud-storage-objects-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Objects API
  slug: gcp-cloud-storage-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-objects-api-openapi.yml
- filename: gcp-cloud-storage-operations-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Operations API
  slug: gcp-cloud-storage-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-operations-api-openapi.yml
- filename: gcp-cloud-storage-projects-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Projects API
  slug: gcp-cloud-storage-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-projects-api-openapi.yml
- filename: gcp-cloud-storage-rapidcaches-api-openapi.yml
  format: yaml
  label: Google Cloud Storage Rapid Caches API
  slug: gcp-cloud-storage-rapidcaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcp-cloud-storage/openapi/gcp-cloud-storage-rapidcaches-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/v2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Google Cloud Storage Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google Cloud Storage publishes 5 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Cloud Storage API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Cloud Storage
provider_slug: gcp-cloud-storage
schemes:
- description: OAuth 2.0 authentication for Google Cloud APIs
  flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/v2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/gcp-cloud-storage-json-api-openapi.yml
scope_count: 5
scope_names:
- https://www.googleapis.com/auth/cloud-platform
- https://www.googleapis.com/auth/cloud-platform.read-only
- https://www.googleapis.com/auth/devstorage.full_control
- https://www.googleapis.com/auth/devstorage.read_only
- https://www.googleapis.com/auth/devstorage.read_write
scopes:
- description: View and manage your data across Google Cloud services
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-platform
- description: View your data across Google Cloud services
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/cloud-platform.read-only
- description: Full control of Cloud Storage resources
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/devstorage.full_control
- description: View your data in Cloud Storage
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/devstorage.read_only
- description: Manage your data in Cloud Storage
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/devstorage.read_write
slug: gcp-cloud-storage-scopes
source_filename: gcp-cloud-storage-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/gcp-cloud-storage-json-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/gcp-cloud-storage-json-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/v2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n  description: OAuth 2.0 authentication for Google Cloud APIs\nscopes:\n- scope: https://www.googleapis.com/auth/cloud-platform\n  description: View and manage your data across Google Cloud services\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gcp-cloud-storage-json-api-openapi.yml\n- scope: https://www.googleapis.com/auth/cloud-platform.read-only\n  description: View your data across Google Cloud services\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gcp-cloud-storage-json-api-openapi.yml\n- scope: https://www.googleapis.com/auth/devstorage.full_control\n  description: Full control of Cloud Storage resources\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/gcp-cloud-storage-json-api-openapi.yml\n- scope: https://www.googleapis.com/auth/devstorage.read_only\n  description: View your data in Cloud Storage\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gcp-cloud-storage-json-api-openapi.yml\n- scope: https://www.googleapis.com/auth/devstorage.read_write\n  description: Manage your data in Cloud Storage\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gcp-cloud-storage-json-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/gcp-cloud-storage/scopes/gcp-cloud-storage-scopes.yml
summary_line: 5 scopes · authorizationCode
tags:
- Archival
- Backup
- Blob Storage
- Cloud Storage
- Data
- File Storage
- Google Cloud
- Object Storage
- Storage
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
