---
api_specs:
- filename: flexisite-io-blocks-api-openapi.yml
  format: yaml
  label: FlexiSite.io Blocks API
  slug: flexisite-io-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-blocks-api-openapi.yml
- filename: flexisite-io-commerce-api-openapi.yml
  format: yaml
  label: FlexiSite.io Commerce API
  slug: flexisite-io-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-commerce-api-openapi.yml
- filename: flexisite-io-drafts-api-openapi.yml
  format: yaml
  label: FlexiSite.io Drafts API
  slug: flexisite-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-drafts-api-openapi.yml
- filename: flexisite-io-facts-api-openapi.yml
  format: yaml
  label: FlexiSite.io Facts API
  slug: flexisite-io-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-facts-api-openapi.yml
- filename: flexisite-io-me-api-openapi.yml
  format: yaml
  label: FlexiSite.io Me API
  slug: flexisite-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-me-api-openapi.yml
- filename: flexisite-io-media-api-openapi.yml
  format: yaml
  label: FlexiSite.io Media API
  slug: flexisite-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-media-api-openapi.yml
- filename: flexisite-io-quick-build-api-openapi.yml
  format: yaml
  label: FlexiSite.io Quick Build API
  slug: flexisite-io-quick-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-quick-build-api-openapi.yml
- filename: flexisite-io-subdomains-api-openapi.yml
  format: yaml
  label: FlexiSite.io Subdomains API
  slug: flexisite-io-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-subdomains-api-openapi.yml
- filename: flexisite-io-templates-api-openapi.yml
  format: yaml
  label: FlexiSite.io Templates API
  slug: flexisite-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-templates-api-openapi.yml
- filename: flexisite-io-validate-api-openapi.yml
  format: yaml
  label: FlexiSite.io Validate API
  slug: flexisite-io-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-validate-api-openapi.yml
authorization_urls:
- https://flexisite.io/oauth/authorize
description: ''
docs: https://flexisite.io/llms-full.txt
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: FlexiSite.io Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'FlexiSite.io publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the FlexiSite.io API on a user''s behalf.


  Tokens are issued from https://flexisite.io/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FlexiSite.io
provider_slug: flexisite-io
schemes:
- description: Optional OAuth 2.1 + PKCE for post-claim owner updates via /me/site.
  flows:
  - authorizationUrl: https://flexisite.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://flexisite.io/api/oauth/token
  name: oauth2
  source: openapi/flexisite-io-openapi.yml
scope_count: 6
scope_names:
- ops:read
- ops:write
- payments:setup
- publish:write
- site:read
- site:write
scopes:
- description: Read the owner's business summary, orders, bookings, and customer inquiries
  flows:
  - authorizationCode
  scope: ops:read
- description: Fulfill orders, approve/decline bookings, and reply to customer inquiries
  flows:
  - authorizationCode
  scope: ops:write
- description: Generate a single-use Stripe Connect onboarding link for the owner
  flows:
  - authorizationCode
  scope: payments:setup
- description: Publish updates directly to the owner's live domain
  flows:
  - authorizationCode
  scope: publish:write
- description: Read the owner's claimed website as Site Spec v2
  flows:
  - authorizationCode
  scope: site:read
- description: Modify sections and settings on the owner's website
  flows:
  - authorizationCode
  scope: site:write
slug: flexisite-io-scopes
source_filename: flexisite-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/flexisite-io-openapi.yml\n- https://flexisite.io/.well-known/oauth-protected-resource\nschemes:\n- name: oauth2\n  source: openapi/flexisite-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://flexisite.io/oauth/authorize\n    tokenUrl: https://flexisite.io/api/oauth/token\n  description: Optional OAuth 2.1 + PKCE for post-claim owner updates via /me/site.\nscopes:\n- scope: ops:read\n  description: Read the owner's business summary, orders, bookings, and customer inquiries\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/flexisite-io-openapi.yml\n- scope: ops:write\n  description: Fulfill orders, approve/decline bookings, and reply to customer inquiries\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/flexisite-io-openapi.yml\n- scope: payments:setup\n  description: Generate a single-use Stripe Connect onboarding link for the owner\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/flexisite-io-openapi.yml\n- scope: publish:write\n  description: Publish updates directly to the owner's live domain\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/flexisite-io-openapi.yml\n- scope: site:read\n  description: Read the owner's claimed website as Site Spec v2\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/flexisite-io-openapi.yml\n- scope: site:write\n  description: Modify sections and settings on the owner's website\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/flexisite-io-openapi.yml\ndocs: https://flexisite.io/llms-full.txt\n"
source_yaml_url: https://artifacts.apis.io/flexisite-io/scopes/flexisite-io-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Company
- Website Builder
- Booking
- E-Commerce
- Payments
- MCP
- Small Business
- AI Agents
token_bound: false
token_urls:
- https://flexisite.io/api/oauth/token
---
