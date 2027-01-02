---
api_specs:
- filename: neuraldraft-io-blog-api-openapi.yml
  format: yaml
  label: Neural Draft Blog API
  slug: neuraldraft-io-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-blog-api-openapi.yml
- filename: neuraldraft-io-booking-api-openapi.yml
  format: yaml
  label: Neural Draft Booking API
  slug: neuraldraft-io-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-booking-api-openapi.yml
- filename: neuraldraft-io-brand-api-openapi.yml
  format: yaml
  label: Neural Draft Brand API
  slug: neuraldraft-io-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-brand-api-openapi.yml
- filename: neuraldraft-io-commerce-api-openapi.yml
  format: yaml
  label: Neural Draft Commerce API
  slug: neuraldraft-io-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-commerce-api-openapi.yml
- filename: neuraldraft-io-components-api-openapi.yml
  format: yaml
  label: Neural Draft Components API
  slug: neuraldraft-io-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-components-api-openapi.yml
- filename: neuraldraft-io-content-api-openapi.yml
  format: yaml
  label: Neural Draft Content API
  slug: neuraldraft-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-content-api-openapi.yml
- filename: neuraldraft-io-forms-api-openapi.yml
  format: yaml
  label: Neural Draft Forms API
  slug: neuraldraft-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-forms-api-openapi.yml
- filename: neuraldraft-io-galleries-api-openapi.yml
  format: yaml
  label: Neural Draft Galleries API
  slug: neuraldraft-io-galleries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-galleries-api-openapi.yml
- filename: neuraldraft-io-health-api-openapi.yml
  format: yaml
  label: Neural Draft Health API
  slug: neuraldraft-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-health-api-openapi.yml
- filename: neuraldraft-io-images-api-openapi.yml
  format: yaml
  label: Neural Draft Images API
  slug: neuraldraft-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-images-api-openapi.yml
- filename: neuraldraft-io-jobs-api-openapi.yml
  format: yaml
  label: Neural Draft Jobs API
  slug: neuraldraft-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-jobs-api-openapi.yml
- filename: neuraldraft-io-pages-api-openapi.yml
  format: yaml
  label: Neural Draft Pages API
  slug: neuraldraft-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-pages-api-openapi.yml
- filename: neuraldraft-io-projects-api-openapi.yml
  format: yaml
  label: Neural Draft Projects API
  slug: neuraldraft-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-projects-api-openapi.yml
- filename: neuraldraft-io-social-api-openapi.yml
  format: yaml
  label: Neural Draft Social API
  slug: neuraldraft-io-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-social-api-openapi.yml
- filename: neuraldraft-io-webhooks-api-openapi.yml
  format: yaml
  label: Neural Draft Webhooks API
  slug: neuraldraft-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuraldraft-io/openapi/neuraldraft-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.neuraldraft.io/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Neural Draft Scopes
name_suffix: OAuth Scopes
note: 'Scopes are assigned to workspace API keys (not an OAuth flow on /v1); "blog:*" grants every blog: scope. The hosted MCP connector uses OAuth with the single scope "mcp" (scopes_supported in its protected-resource document).'
oauth_evidence: true
overview: 'Neural Draft publishes 35 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Neural Draft API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Neural Draft
provider_slug: neuraldraft-io
schemes: []
scope_count: 35
scope_names:
- brand:read
- brand:write
- content:read
- content:write
- components:read
- components:write
- pages:read
- pages:write
- galleries:read
- galleries:write
- images:read
- images:write
- blog:read
- blog:write
- blog:publish
- social:read
- social:write
- social:publish
- booking:read
- booking:write
- booking:confirm
- booking:cancel
- commerce:read
- commerce:write
- orders:read
- orders:write
- orders:refund
- forms:read
- forms:write
- jobs:read
- jobs:cancel
- webhooks:read
- webhooks:write
- '*'
- mcp
scopes:
- description: GET /v1/brand
  flows: []
  scope: brand:read
- description: PATCH /v1/brand
  flows: []
  scope: brand:write
- description: /v1/content (site texts, translation keys)
  flows: []
  scope: content:read
- description: /v1/content (site texts, translation keys)
  flows: []
  scope: content:write
- description: /v1/components
  flows: []
  scope: components:read
- description: /v1/components
  flows: []
  scope: components:write
- description: /v1/pages
  flows: []
  scope: pages:read
- description: /v1/pages
  flows: []
  scope: pages:write
- description: /v1/galleries
  flows: []
  scope: galleries:read
- description: /v1/galleries
  flows: []
  scope: galleries:write
- description: /v1/images
  flows: []
  scope: images:read
- description: /v1/images
  flows: []
  scope: images:write
- description: /v1/blog-posts, categories, tags
  flows: []
  scope: blog:read
- description: /v1/blog-posts, categories, tags
  flows: []
  scope: blog:write
- description: publishing blog posts
  flows: []
  scope: blog:publish
- description: /v1/social-posts, /v1/social-accounts
  flows: []
  scope: social:read
- description: /v1/social-posts, /v1/social-accounts
  flows: []
  scope: social:write
- description: publishing social posts
  flows: []
  scope: social:publish
- description: services, availability, settings, bookings
  flows: []
  scope: booking:read
- description: services, availability, settings, bookings
  flows: []
  scope: booking:write
- description: confirming bookings
  flows: []
  scope: booking:confirm
- description: cancelling bookings
  flows: []
  scope: booking:cancel
- description: products, variants, categories
  flows: []
  scope: commerce:read
- description: products, variants, categories
  flows: []
  scope: commerce:write
- description: /v1/orders
  flows: []
  scope: orders:read
- description: /v1/orders
  flows: []
  scope: orders:write
- description: /v1/orders refunds
  flows: []
  scope: orders:refund
- description: /v1/newsletters, /v1/contact-forms (admin list/delete)
  flows: []
  scope: forms:read
- description: /v1/newsletters, /v1/contact-forms (admin list/delete)
  flows: []
  scope: forms:write
- description: /v1/jobs
  flows: []
  scope: jobs:read
- description: /v1/jobs
  flows: []
  scope: jobs:cancel
- description: /v1/webhook-endpoints, /v1/webhook-deliveries
  flows: []
  scope: webhooks:read
- description: /v1/webhook-endpoints, /v1/webhook-deliveries
  flows: []
  scope: webhooks:write
- description: full access
  flows: []
  scope: '*'
- description: Hosted connector access (OAuth)
  flows: []
  scope: mcp
slug: neuraldraft-io-scopes
source_filename: neuraldraft-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.neuraldraft.io/authentication.md\n- https://neuraldraft.io/.well-known/oauth-protected-resource\ndocs: https://docs.neuraldraft.io/authentication\nnote: 'Scopes are assigned to workspace API keys (not an OAuth flow on /v1); \"blog:*\" grants every blog: scope.\n  The hosted MCP connector uses OAuth with the single scope \"mcp\" (scopes_supported in its protected-resource document).'\nscopes:\n- name: brand:read\n  description: GET /v1/brand\n  surface: api-key\n- name: brand:write\n  description: PATCH /v1/brand\n  surface: api-key\n- name: content:read\n  description: /v1/content (site texts, translation keys)\n  surface: api-key\n- name: content:write\n  description: /v1/content (site texts, translation keys)\n  surface: api-key\n- name: components:read\n  description: /v1/components\n  surface: api-key\n- name: components:write\n  description: /v1/components\n  surface: api-key\n- name: pages:read\n  description:\
  \ /v1/pages\n  surface: api-key\n- name: pages:write\n  description: /v1/pages\n  surface: api-key\n- name: galleries:read\n  description: /v1/galleries\n  surface: api-key\n- name: galleries:write\n  description: /v1/galleries\n  surface: api-key\n- name: images:read\n  description: /v1/images\n  surface: api-key\n- name: images:write\n  description: /v1/images\n  surface: api-key\n- name: blog:read\n  description: /v1/blog-posts, categories, tags\n  surface: api-key\n- name: blog:write\n  description: /v1/blog-posts, categories, tags\n  surface: api-key\n- name: blog:publish\n  description: publishing blog posts\n  surface: api-key\n- name: social:read\n  description: /v1/social-posts, /v1/social-accounts\n  surface: api-key\n- name: social:write\n  description: /v1/social-posts, /v1/social-accounts\n  surface: api-key\n- name: social:publish\n  description: publishing social posts\n  surface: api-key\n- name: booking:read\n  description: services, availability, settings, bookings\n\
  \  surface: api-key\n- name: booking:write\n  description: services, availability, settings, bookings\n  surface: api-key\n- name: booking:confirm\n  description: confirming bookings\n  surface: api-key\n- name: booking:cancel\n  description: cancelling bookings\n  surface: api-key\n- name: commerce:read\n  description: products, variants, categories\n  surface: api-key\n- name: commerce:write\n  description: products, variants, categories\n  surface: api-key\n- name: orders:read\n  description: /v1/orders\n  surface: api-key\n- name: orders:write\n  description: /v1/orders\n  surface: api-key\n- name: orders:refund\n  description: /v1/orders refunds\n  surface: api-key\n- name: forms:read\n  description: /v1/newsletters, /v1/contact-forms (admin list/delete)\n  surface: api-key\n- name: forms:write\n  description: /v1/newsletters, /v1/contact-forms (admin list/delete)\n  surface: api-key\n- name: jobs:read\n  description: /v1/jobs\n  surface: api-key\n- name: jobs:cancel\n  description:\
  \ /v1/jobs\n  surface: api-key\n- name: webhooks:read\n  description: /v1/webhook-endpoints, /v1/webhook-deliveries\n  surface: api-key\n- name: webhooks:write\n  description: /v1/webhook-endpoints, /v1/webhook-deliveries\n  surface: api-key\n- name: '*'\n  description: full access\n  surface: api-key\n- name: mcp\n  description: Hosted connector access (OAuth)\n  surface: oauth\n  resource: https://neuraldraft.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/neuraldraft-io/scopes/neuraldraft-io-scopes.yml
summary_line: 35 scopes
tags:
- Company
- Website Hosting
- CMS
- Blogging
- Booking
- E-Commerce
- MCP
- Artificial Intelligence
- Headless CMS
- Webhook
token_bound: false
token_urls: []
---
