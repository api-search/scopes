---
api_specs:
- filename: phone-harness-account-api-openapi.yml
  format: yaml
  label: Phone Harness Account API
  slug: phone-harness-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-account-api-openapi.yml
- filename: phone-harness-adb-api-openapi.yml
  format: yaml
  label: Phone Harness ADB API
  slug: phone-harness-adb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-adb-api-openapi.yml
- filename: phone-harness-history-api-openapi.yml
  format: yaml
  label: Phone Harness History API
  slug: phone-harness-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-history-api-openapi.yml
- filename: phone-harness-imessage-api-openapi.yml
  format: yaml
  label: Phone Harness I Message API
  slug: phone-harness-imessage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-imessage-api-openapi.yml
- filename: phone-harness-phone-api-openapi.yml
  format: yaml
  label: Phone Harness Phone API
  slug: phone-harness-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-phone-api-openapi.yml
- filename: phone-harness-service-api-openapi.yml
  format: yaml
  label: Phone Harness Service API
  slug: phone-harness-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-service-api-openapi.yml
- filename: phone-harness-sessions-api-openapi.yml
  format: yaml
  label: Phone Harness Sessions API
  slug: phone-harness-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phone-harness/openapi/phone-harness-sessions-api-openapi.yml
authorization_urls: []
description: ''
docs: https://phone-harness.com/docs/guides/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Phone Harness Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Phone Harness publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Phone Harness API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Phone Harness
provider_slug: phone-harness
schemes: []
scope_count: 1
scope_names:
- phone:drive
scopes:
- description: Start, use and stop your phones, and read your account. Cannot manage the account (API keys, credit, billing, resets, iMessage settings, webhook test answer 403 scope_limited).
  flows: []
  scope: phone:drive
slug: phone-harness-scopes
source_filename: phone-harness-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Phone Harness OAuth scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://mcp.phone-harness.com/.well-known/oauth-protected-resource/mcp\ndocs: https://phone-harness.com/docs/guides/mcp-server\nscopes:\n- name: phone:drive\n  description: Start, use and stop your phones, and read your account. Cannot manage the account (API keys, credit, billing, resets, iMessage settings, webhook test answer 403 scope_limited).\n  applies_to: https://mcp.phone-harness.com/mcp\n"
source_yaml_url: https://artifacts.apis.io/phone-harness/scopes/phone-harness-scopes.yml
summary_line: 1 scope
tags:
- Company
- Mobile Devices
- Cloud Phones
- Android
- I Phone
- I Message
- AI Agents
- Device Automation
- MCP
token_bound: false
token_urls: []
---
