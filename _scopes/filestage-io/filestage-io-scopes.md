---
api_specs:
- filename: filestage-io-comments-api-openapi.yml
  format: yaml
  label: Filestage Comments API
  slug: filestage-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-comments-api-openapi.yml
- filename: filestage-io-files-api-openapi.yml
  format: yaml
  label: Filestage Files API
  slug: filestage-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-files-api-openapi.yml
- filename: filestage-io-folders-api-openapi.yml
  format: yaml
  label: Filestage Folders API
  slug: filestage-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-folders-api-openapi.yml
- filename: filestage-io-project-templates-api-openapi.yml
  format: yaml
  label: Filestage Project templates API
  slug: filestage-io-project-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-project-templates-api-openapi.yml
- filename: filestage-io-projects-api-openapi.yml
  format: yaml
  label: Filestage Projects API
  slug: filestage-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-projects-api-openapi.yml
- filename: filestage-io-reviewer-groups-api-openapi.yml
  format: yaml
  label: Filestage Reviewer groups API
  slug: filestage-io-reviewer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-reviewer-groups-api-openapi.yml
- filename: filestage-io-reviews-api-openapi.yml
  format: yaml
  label: Filestage Reviews API
  slug: filestage-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-reviews-api-openapi.yml
- filename: filestage-io-sections-api-openapi.yml
  format: yaml
  label: Filestage Sections API
  slug: filestage-io-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-sections-api-openapi.yml
- filename: filestage-io-team-members-api-openapi.yml
  format: yaml
  label: Filestage Team members API
  slug: filestage-io-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-team-members-api-openapi.yml
- filename: filestage-io-webhooks-api-openapi.yml
  format: yaml
  label: Filestage Webhooks API
  slug: filestage-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Filestage Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Filestage publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Filestage API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Filestage
provider_slug: filestage-io
schemes: []
scope_count: 1
scope_names:
- full_access
scopes:
- description: Only scope advertised in scopes_supported of the authorization server metadata; the help article says the connector acts with the signed-in user's own Filestage permissions.
  flows: []
  scope: full_access
slug: filestage-io-scopes
source_filename: filestage-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Filestage OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://api.filestage.io/.well-known/oauth-authorization-server\napplies_to: MCP connector (https://api.filestage.io/integrations/mcp); the REST API uses bearer API keys, not OAuth scopes\nscopes:\n- name: full_access\n  description: Only scope advertised in scopes_supported of the authorization server metadata; the help article says the connector acts with the signed-in user's own Filestage permissions.\n"
source_yaml_url: https://artifacts.apis.io/filestage-io/scopes/filestage-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Online Proofing
- Review And Approval
- Creative Collaboration
- Content Governance
- Marketing Compliance
- Workflow Automation
- MCP
- Webhook
token_bound: false
token_urls: []
---
