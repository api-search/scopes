---
api_specs:
- filename: mcpfax-de-balance-api-openapi.yml
  format: yaml
  label: mcpfax Balance API
  slug: mcpfax-de-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-balance-api-openapi.yml
- filename: mcpfax-de-contacts-api-openapi.yml
  format: yaml
  label: mcpfax Contacts API
  slug: mcpfax-de-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-contacts-api-openapi.yml
- filename: mcpfax-de-fax-api-openapi.yml
  format: yaml
  label: mcpfax Fax API
  slug: mcpfax-de-fax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-fax-api-openapi.yml
- filename: mcpfax-de-faxes-api-openapi.yml
  format: yaml
  label: mcpfax Faxes API
  slug: mcpfax-de-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpfax-de/openapi/mcpfax-de-faxes-api-openapi.yml
authorization_urls:
- https://mcpfax.de/oauth/authorize.php
description: ''
docs: https://mcpfax.de/api.php
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: mcpfax Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares a single scope, fax. The docs publish no separate scopes reference page. API keys (mfx_ prefix) are an alternative to OAuth and the docs describe no per-key scoping.
oauth_evidence: true
overview: 'mcpfax publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the mcpfax API on a user''s behalf.


  Tokens are issued from https://mcpfax.de/oauth/token.php.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: mcpfax
provider_slug: mcpfax-de
schemes:
- flows:
  - authorizationUrl: https://mcpfax.de/oauth/authorize.php
    flow: authorizationCode
    tokenUrl: https://mcpfax.de/oauth/token.php
  name: oauth
  source: openapi/mcpfax-de-openapi.yml
scope_count: 1
scope_names:
- fax
scopes:
- description: Send faxes and read fax status
  flows:
  - authorizationCode
  scope: fax
slug: mcpfax-de-scopes
source_filename: mcpfax-de-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcpfax.de/api.php\nschemes:\n- name: oauth\n  source: openapi/mcpfax-de-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcpfax.de/oauth/authorize.php\n    tokenUrl: https://mcpfax.de/oauth/token.php\nscopes:\n- scope: fax\n  description: Send faxes and read fax status\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mcpfax-de-openapi.yml\ndocs: https://mcpfax.de/api.php\nnote: The OpenAPI declares a single scope, fax. The docs publish no separate scopes\n  reference page. API keys (mfx_ prefix) are an alternative to OAuth and the docs\n  describe no per-key scoping.\n"
source_yaml_url: https://artifacts.apis.io/mcpfax-de/scopes/mcpfax-de-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Fax
- Online Fax
- MCP
- Messaging
- Communications
- Austria
token_bound: false
token_urls:
- https://mcpfax.de/oauth/token.php
---
