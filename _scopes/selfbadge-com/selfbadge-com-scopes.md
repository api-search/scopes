---
api_specs:
- filename: selfbadge-com-organizations-api-openapi.yml
  format: yaml
  label: SelfBadge Organizations API
  slug: selfbadge-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-organizations-api-openapi.yml
- filename: selfbadge-com-partners-api-openapi.yml
  format: yaml
  label: SelfBadge Partners API
  slug: selfbadge-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-partners-api-openapi.yml
- filename: selfbadge-com-people-api-openapi.yml
  format: yaml
  label: SelfBadge People API
  slug: selfbadge-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/selfbadge-com/openapi/selfbadge-com-people-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: SelfBadge Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SelfBadge publishes 7 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SelfBadge API on a user''s behalf.


  Tokens are issued from https://selfbadge.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SelfBadge
provider_slug: selfbadge-com
schemes:
- description: For partners only (a client from SelfBadge). Client credentials at https://selfbadge.com/oauth/token; metadata at https://selfbadge.com/.well-known/oauth-authorization-server.
  flows:
  - flow: clientCredentials
    tokenUrl: https://selfbadge.com/oauth/token
  name: partnerOAuth
  source: openapi/selfbadge-com-openapi.yml
scope_count: 7
scope_names:
- claim-links:write
- claims:attest
- plans:write
- profiles:read
- profiles:read_public
- profiles:update
- profiles:write
scopes:
- description: Create signed claim links for this client's drafts and for profiles made from public sources.
  flows:
  - clientCredentials
  scope: claim-links:write
- description: Claim a profile for a person whose identity this client confirmed (needs the attested claims capability).
  flows:
  - clientCredentials
  scope: claims:attest
- description: Give Pro for an order, and revoke it after a refund or a withdrawal (needs the plans or revoke capability).
  flows:
  - clientCredentials
  scope: plans:write
- description: Read the status of the profiles this client submitted.
  flows:
  - clientCredentials
  scope: profiles:read
- description: Read the whole public page of the profiles this client created or manages (?view=public).
  flows:
  - clientCredentials
  scope: profiles:read_public
- description: Change or remove the facts this client added, on its drafts and on profiles claimed through it (needs the update facts capability).
  flows:
  - clientCredentials
  scope: profiles:update
- description: Submit draft profiles, and delete them while they are still drafts.
  flows:
  - clientCredentials
  scope: profiles:write
slug: selfbadge-com-scopes
source_filename: selfbadge-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/selfbadge-com-openapi.yml\nschemes:\n- name: partnerOAuth\n  source: openapi/selfbadge-com-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://selfbadge.com/oauth/token\n  description: For partners only (a client from SelfBadge). Client credentials at https://selfbadge.com/oauth/token;\n    metadata at https://selfbadge.com/.well-known/oauth-authorization-server.\nscopes:\n- scope: claim-links:write\n  description: Create signed claim links for this client's drafts and for profiles made from\n    public sources.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/selfbadge-com-openapi.yml\n- scope: claims:attest\n  description: Claim a profile for a person whose identity this client confirmed (needs the\n    attested claims capability).\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/selfbadge-com-openapi.yml\n- scope: plans:write\n  description: Give Pro for an order, and revoke\
  \ it after a refund or a withdrawal (needs the\n    plans or revoke capability).\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/selfbadge-com-openapi.yml\n- scope: profiles:read\n  description: Read the status of the profiles this client submitted.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/selfbadge-com-openapi.yml\n- scope: profiles:read_public\n  description: Read the whole public page of the profiles this client created or manages (?view=public).\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/selfbadge-com-openapi.yml\n- scope: profiles:update\n  description: Change or remove the facts this client added, on its drafts and on profiles claimed\n    through it (needs the update facts capability).\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/selfbadge-com-openapi.yml\n- scope: profiles:write\n  description: Submit draft profiles, and delete them while they are still drafts.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/selfbadge-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/selfbadge-com/scopes/selfbadge-com-scopes.yml
summary_line: 7 scopes · clientCredentials
tags:
- Verified Profiles
- AI Check
- Structured Data
- Person Schema
- Organization Profiles
token_bound: false
token_urls:
- https://selfbadge.com/oauth/token
---
