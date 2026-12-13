---
api_specs:
- filename: slides-com-account-api-openapi.yml
  format: yaml
  label: Slides Account API
  slug: slides-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-account-api-openapi.yml
- filename: slides-com-browse-decks-api-openapi.yml
  format: yaml
  label: Slides Browse decks API
  slug: slides-com-browse-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-browse-decks-api-openapi.yml
- filename: slides-com-exports-api-openapi.yml
  format: yaml
  label: Slides Exports API
  slug: slides-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-exports-api-openapi.yml
- filename: slides-com-manage-decks-api-openapi.yml
  format: yaml
  label: Slides Manage decks API
  slug: slides-com-manage-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-manage-decks-api-openapi.yml
- filename: slides-com-sharing-api-openapi.yml
  format: yaml
  label: Slides Sharing API
  slug: slides-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-sharing-api-openapi.yml
- filename: slides-com-slides-api-openapi.yml
  format: yaml
  label: Slides Slides API
  slug: slides-com-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-slides-api-openapi.yml
- filename: slides-com-team-api-openapi.yml
  format: yaml
  label: Slides Team API
  slug: slides-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slides-com/openapi/slides-com-team-api-openapi.yml
authorization_urls:
- https://slides.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Slides Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Slides publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Slides API on a user''s behalf.


  Tokens are issued from https://slides.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Slides
provider_slug: slides-com
schemes:
- description: Public clients use authorization code flow with S256 PKCE. The default resource is the REST API.
  flows:
  - authorizationUrl: https://slides.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://slides.com/oauth/token
  name: oauth2
  source: openapi/slides-com-openapi.yml
scope_count: 2
scope_names:
- manage
- read
scopes:
- description: 'Full access: view, create, edit, share, and move presentations to trash where permitted.'
  flows:
  - authorizationCode
  scope: manage
- description: 'Read-only: view presentations you can access.'
  flows:
  - authorizationCode
  scope: read
slug: slides-com-scopes
source_filename: slides-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/slides-com-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/slides-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://slides.com/oauth/authorize\n    tokenUrl: https://slides.com/oauth/token\n  description: Public clients use authorization code flow with S256 PKCE. The default resource\n    is the REST API.\nscopes:\n- scope: manage\n  description: 'Full access: view, create, edit, share, and move presentations to trash where\n    permitted.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/slides-com-openapi.yml\n- scope: read\n  description: 'Read-only: view presentations you can access.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/slides-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/slides-com/scopes/slides-com-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Presentation
- Collaboration
- Artificial Intelligence
- Software-as-a-Service
- Slides
token_bound: false
token_urls:
- https://slides.com/oauth/token
---
