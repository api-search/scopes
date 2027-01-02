---
api_specs:
- filename: flxbl-io-openapi-generated.yml
  format: yaml
  label: FLXBL API
  slug: flxbl-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flxbl-io/openapi/_ae-authored/flxbl-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.flxbl.io/sfp-server/api-reference/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: FLXBL Scopes
name_suffix: OAuth Scopes
note: No OAuth-scope registry is published in the public docs. If/when the provider documents a scope string catalogue, this file should be rewritten with a scopes-only focus and the docs page added as source.
oauth_evidence: true
overview: 'FLXBL publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the FLXBL API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FLXBL
provider_slug: flxbl-io
schemes: []
scope_count: 1
scope_names:
- sfp:read
scopes:
- description: Read-only scope on application tokens used against the MCP endpoint (/sfp/api/mcp). A token scoped sfp:read cannot invoke write actions via MCP.
  flows: []
  scope: sfp:read
slug: flxbl-io-scopes
source_filename: flxbl-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.flxbl.io/sfp-server/api-reference/mcp\n- https://docs.flxbl.io/sfp-server/api-reference/application-tokens\ndocs: https://docs.flxbl.io/sfp-server/api-reference/mcp\ndocs_additional:\n- https://docs.flxbl.io/sfp-server/api-reference/application-tokens\nsummary: |\n  sfp server authentication is authorization-by-role (member / owner /\n  application) rather than OAuth-scope-string based. The one scope-string\n  example documented in public docs is on MCP + application tokens:\n  \"Tokens scoped sfp:read cannot invoke write actions.\" Beyond that,\n  authorization is enforced by role and by resource ownership\n  (webhooks only by their creator's account with owner role, etc.).\nscopes:\n- name: sfp:read\n  description: |\n    Read-only scope on application tokens used against the MCP endpoint\n    (/sfp/api/mcp). A token scoped sfp:read cannot invoke write actions\n    via MCP.\n  source: https://docs.flxbl.io/sfp-server/api-reference/mcp\n\
  roles:\n- name: member\n  description: List environments, see metadata.\n  cannot:\n  - retrieve Salesforce credentials\n  - register orgs\n- name: owner\n  description: Full access, including org registration and credential retrieval; required for webhook / application-token / SSO-provider / audit-export operations.\n- name: application\n  description: Non-interactive CI/CD tokens; can retrieve credentials for automated deployments. Can delete a single pool instance; register with --limited capabilities.\nnote: |\n  No OAuth-scope registry is published in the public docs. If/when the\n  provider documents a scope string catalogue, this file should be\n  rewritten with a scopes-only focus and the docs page added as source.\n"
source_yaml_url: https://artifacts.apis.io/flxbl-io/scopes/flxbl-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Salesforce
- DevOps
- CI/CD
- Release Management
- Developer Tools
- Software Delivery
- Collaboration
token_bound: false
token_urls: []
---
