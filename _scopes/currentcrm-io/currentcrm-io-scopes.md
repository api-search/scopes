---
api_specs:
- filename: currentcrm-io-activity-api-openapi.yml
  format: yaml
  label: Current Activity API
  slug: currentcrm-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-activity-api-openapi.yml
- filename: currentcrm-io-calls-api-openapi.yml
  format: yaml
  label: Current Calls API
  slug: currentcrm-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-calls-api-openapi.yml
- filename: currentcrm-io-me-api-openapi.yml
  format: yaml
  label: Current Me API
  slug: currentcrm-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-me-api-openapi.yml
- filename: currentcrm-io-numbers-api-openapi.yml
  format: yaml
  label: Current Numbers API
  slug: currentcrm-io-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-numbers-api-openapi.yml
- filename: currentcrm-io-people-api-openapi.yml
  format: yaml
  label: Current People API
  slug: currentcrm-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-people-api-openapi.yml
- filename: currentcrm-io-prospects-api-openapi.yml
  format: yaml
  label: Current Prospects API
  slug: currentcrm-io-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-prospects-api-openapi.yml
- filename: currentcrm-io-webhooks-api-openapi.yml
  format: yaml
  label: Current Webhooks API
  slug: currentcrm-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currentcrm-io/openapi/currentcrm-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://currentcrm.io/help/claude
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Current Scopes
name_suffix: OAuth Scopes
note: The REST API uses bearer API keys with read only or read and write access, not OAuth scopes.
oauth_evidence: true
overview: 'Current publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Current API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Current
provider_slug: currentcrm-io
schemes: []
scope_count: 1
scope_names:
- current
scopes:
- description: Access to one Current workspace the user approves, for the MCP connector (scopes_supported in the authorization-server and protected-resource metadata).
  flows: []
  scope: current
slug: currentcrm-io-scopes
source_filename: currentcrm-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://currentcrm.io/.well-known/oauth-authorization-server\n- https://currentcrm.io/.well-known/oauth-protected-resource\ndocs: https://currentcrm.io/help/claude\nscopes:\n- name: current\n  description: Access to one Current workspace the user approves, for the MCP connector (scopes_supported in the authorization-server and protected-resource metadata).\n  applies_to: https://currentcrm.io/mcp\nnote: The REST API uses bearer API keys with read only or read and write access, not OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/currentcrm-io/scopes/currentcrm-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- CRM
- Sales
- Power Dialer
- Cold-Calling
- Telephony
- MCP
- Webhook
token_bound: false
token_urls: []
---
