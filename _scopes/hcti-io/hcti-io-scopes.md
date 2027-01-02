---
api_specs:
- filename: hcti-io-api-keys-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image API Keys API
  slug: hcti-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-api-keys-api-openapi.yml
- filename: hcti-io-asset-library-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Asset Library API
  slug: hcti-io-asset-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-asset-library-api-openapi.yml
- filename: hcti-io-feedback-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Feedback API
  slug: hcti-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-feedback-api-openapi.yml
- filename: hcti-io-images-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Images API
  slug: hcti-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-images-api-openapi.yml
- filename: hcti-io-og-configs-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image OG Configs API
  slug: hcti-io-og-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-og-configs-api-openapi.yml
- filename: hcti-io-proxies-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Proxies API
  slug: hcti-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-proxies-api-openapi.yml
- filename: hcti-io-recordings-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Recordings API
  slug: hcti-io-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-recordings-api-openapi.yml
- filename: hcti-io-storage-destinations-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Storage Destinations API
  slug: hcti-io-storage-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-storage-destinations-api-openapi.yml
- filename: hcti-io-templates-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Templates API
  slug: hcti-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-templates-api-openapi.yml
- filename: hcti-io-usage-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Usage API
  slug: hcti-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-usage-api-openapi.yml
- filename: hcti-io-webhooks-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Webhooks API
  slug: hcti-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.htmlcsstoimage.com/getting-started/using-the-api/permissions/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: HTML/CSS to Image Scopes
name_suffix: OAuth Scopes
note: The same permission strings are used as API key permissions (REST, HTTP Basic) and as MCP OAuth scopes; api_keys:* are REST only and not offered to MCP.
oauth_evidence: true
overview: 'HTML/CSS to Image publishes 26 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the HTML/CSS to Image API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HTML/CSS to Image
provider_slug: hcti-io
schemes: []
scope_count: 26
scope_names:
- images:create
- images:read
- images:delete
- images:store
- templates:read
- templates:create_update
- templates:delete
- proxies:read
- proxies:create_update
- proxies:delete
- storage_destinations:read
- storage_destinations:create_update
- storage_destinations:delete
- og_configs:read
- og_configs:create_update
- og_configs:delete
- webhooks:read
- webhooks:create_update
- webhooks:delete
- assets:read
- assets:create_update
- assets:delete
- usage:read
- api_keys:read
- api_keys:create_update
- api_keys:delete
scopes:
- description: Create images from HTML/CSS, URLs, templates, or batches; sign create-and-render URLs; create recordings.
  flows: []
  scope: images:create
- description: List images and recordings and read their details, including recording status.
  flows: []
  scope: images:read
- description: Delete images and recordings.
  flows: []
  scope: images:delete
- description: Use authenticated store endpoints to render and store images and recordings in their configured storage destination, or start a deferred recording.
  flows: []
  scope: images:store
- description: List/read templates and their versions.
  flows: []
  scope: templates:read
- description: Create and update templates.
  flows: []
  scope: templates:create_update
- description: Delete templates.
  flows: []
  scope: templates:delete
- description: List/get proxy configurations, including usernames but never passwords.
  flows: []
  scope: proxies:read
- description: Create/update proxies, credentials, and enabled state.
  flows: []
  scope: proxies:create_update
- description: Delete proxies.
  flows: []
  scope: proxies:delete
- description: List/get storage configurations and test results without secret access keys.
  flows: []
  scope: storage_destinations:read
- description: Create/update storage destinations and credentials; obtain the AWS external ID.
  flows: []
  scope: storage_destinations:create_update
- description: Delete storage destination configurations.
  flows: []
  scope: storage_destinations:delete
- description: List/get OG configurations.
  flows: []
  scope: og_configs:read
- description: Create/update OG configurations.
  flows: []
  scope: og_configs:create_update
- description: Delete OG configurations.
  flows: []
  scope: og_configs:delete
- description: List/get webhooks and inspect known events’ delivery status.
  flows: []
  scope: webhooks:read
- description: Create/update webhooks and send test events.
  flows: []
  scope: webhooks:create_update
- description: Delete webhook configurations and stop queued deliveries.
  flows: []
  scope: webhooks:delete
- description: List uploaded assets and read their metadata and URLs.
  flows: []
  scope: assets:read
- description: Upload or replace files, change display names, and manage public access.
  flows: []
  scope: assets:create_update
- description: Delete uploaded assets.
  flows: []
  scope: assets:delete
- description: Read usage and asset storage totals, and check the maximum batch size.
  flows: []
  scope: usage:read
- description: List/get API key metadata without secrets. REST only.
  flows: []
  scope: api_keys:read
- description: Create/update API keys within the caller’s authority. REST only.
  flows: []
  scope: api_keys:create_update
- description: Disable API keys through DELETE, within the caller’s authority. REST only.
  flows: []
  scope: api_keys:delete
slug: hcti-io-scopes
source_filename: hcti-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.htmlcsstoimage.com/getting-started/using-the-api/permissions/\n- https://mcp.hcti.io/.well-known/oauth-protected-resource\ndocs: https://docs.htmlcsstoimage.com/getting-started/using-the-api/permissions/\nnote: The same permission strings are used as API key permissions (REST, HTTP Basic) and as MCP OAuth scopes; api_keys:* are REST only and not offered to MCP.\nscopes:\n- name: images:create\n  description: Create images from HTML/CSS, URLs, templates, or batches; sign create-and-render URLs; create recordings.\n  surfaces:\n  - rest\n  - mcp\n- name: images:read\n  description: List images and recordings and read their details, including recording status.\n  surfaces:\n  - rest\n  - mcp\n- name: images:delete\n  description: Delete images and recordings.\n  surfaces:\n  - rest\n  - mcp\n- name: images:store\n  description: Use authenticated store endpoints to render and store images and recordings in their\
  \ configured storage destination, or start a deferred recording.\n  surfaces:\n  - rest\n  - mcp\n- name: templates:read\n  description: List/read templates and their versions.\n  surfaces:\n  - rest\n  - mcp\n- name: templates:create_update\n  description: Create and update templates.\n  surfaces:\n  - rest\n  - mcp\n- name: templates:delete\n  description: Delete templates.\n  surfaces:\n  - rest\n  - mcp\n- name: proxies:read\n  description: List/get proxy configurations, including usernames but never passwords.\n  surfaces:\n  - rest\n  - mcp\n- name: proxies:create_update\n  description: Create/update proxies, credentials, and enabled state.\n  surfaces:\n  - rest\n  - mcp\n- name: proxies:delete\n  description: Delete proxies.\n  surfaces:\n  - rest\n  - mcp\n- name: storage_destinations:read\n  description: List/get storage configurations and test results without secret access keys.\n  surfaces:\n  - rest\n  - mcp\n- name: storage_destinations:create_update\n  description: Create/update\
  \ storage destinations and credentials; obtain the AWS external ID.\n  surfaces:\n  - rest\n  - mcp\n- name: storage_destinations:delete\n  description: Delete storage destination configurations.\n  surfaces:\n  - rest\n  - mcp\n- name: og_configs:read\n  description: List/get OG configurations.\n  surfaces:\n  - rest\n  - mcp\n- name: og_configs:create_update\n  description: Create/update OG configurations.\n  surfaces:\n  - rest\n  - mcp\n- name: og_configs:delete\n  description: Delete OG configurations.\n  surfaces:\n  - rest\n  - mcp\n- name: webhooks:read\n  description: List/get webhooks and inspect known events’ delivery status.\n  surfaces:\n  - rest\n  - mcp\n- name: webhooks:create_update\n  description: Create/update webhooks and send test events.\n  surfaces:\n  - rest\n  - mcp\n- name: webhooks:delete\n  description: Delete webhook configurations and stop queued deliveries.\n  surfaces:\n  - rest\n  - mcp\n- name: assets:read\n  description: List uploaded assets and read\
  \ their metadata and URLs.\n  surfaces:\n  - rest\n  - mcp\n- name: assets:create_update\n  description: Upload or replace files, change display names, and manage public access.\n  surfaces:\n  - rest\n  - mcp\n- name: assets:delete\n  description: Delete uploaded assets.\n  surfaces:\n  - rest\n  - mcp\n- name: usage:read\n  description: Read usage and asset storage totals, and check the maximum batch size.\n  surfaces:\n  - rest\n  - mcp\n- name: api_keys:read\n  description: List/get API key metadata without secrets. REST only.\n  surfaces:\n  - rest\n- name: api_keys:create_update\n  description: Create/update API keys within the caller’s authority. REST only.\n  surfaces:\n  - rest\n- name: api_keys:delete\n  description: Disable API keys through DELETE, within the caller’s authority. REST only.\n  surfaces:\n  - rest\n"
source_yaml_url: https://artifacts.apis.io/hcti-io/scopes/hcti-io-scopes.yml
summary_line: 26 scopes
tags:
- Company
- HTML to Image
- Screenshots
- PDF Generation
- Image Generation
- Open Graph Images
- Screen Recording
- MCP
- Webhook
- Templates
token_bound: false
token_urls: []
---
