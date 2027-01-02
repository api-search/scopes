---
api_specs:
- filename: pagetool-io-account-api-openapi.yml
  format: yaml
  label: Pagetool Account API
  slug: pagetool-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagetool-io/openapi/pagetool-io-account-api-openapi.yml
- filename: pagetool-io-build-api-openapi.yml
  format: yaml
  label: Pagetool Build API
  slug: pagetool-io-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagetool-io/openapi/pagetool-io-build-api-openapi.yml
- filename: pagetool-io-payment-api-openapi.yml
  format: yaml
  label: Pagetool Payment API
  slug: pagetool-io-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pagetool-io/openapi/pagetool-io-payment-api-openapi.yml
authorization_urls: []
description: ''
docs: https://pagetool.io/docs/AGENT_API.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Pagetool Scopes
name_suffix: OAuth Scopes
note: Resource scopes come from the protected-resource metadata, not the authorization-server metadata (docs section 5). No dedicated payments scope exists.
oauth_evidence: true
overview: 'Pagetool publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pagetool API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pagetool
provider_slug: pagetool-io
schemes: []
scope_count: 2
scope_names:
- pagetool.sites.read
- pagetool.sites.write
scopes:
- description: Read a site's own data (preview URL, export, payment/domain status).
  flows: []
  scope: pagetool.sites.read
- description: Create, edit, publish, claim, or spend money. pagetool.sites.write implies pagetool.sites.read.
  flows: []
  scope: pagetool.sites.write
slug: pagetool-io-scopes
source_filename: pagetool-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://pagetool.io/docs/AGENT_API.md (section 6)\n- https://pagetool.io/.well-known/oauth-protected-resource\ndocs: https://pagetool.io/docs/AGENT_API.md\nscopes:\n- name: pagetool.sites.read\n  description: Read a site's own data (preview URL, export, payment/domain status).\n- name: pagetool.sites.write\n  description: Create, edit, publish, claim, or spend money. pagetool.sites.write implies pagetool.sites.read.\noidc_scopes:\n- openid\n- offline_access\n- email\nnote: Resource scopes come from the protected-resource metadata, not the authorization-server metadata (docs section 5). No dedicated payments scope exists.\n"
source_yaml_url: https://artifacts.apis.io/pagetool-io/scopes/pagetool-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Website Builder
- Web Hosting
- Artificial Intelligence
- MCP
- Domains
- No-Code
- Agents
token_bound: false
token_urls: []
---
