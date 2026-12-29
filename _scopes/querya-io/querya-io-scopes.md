---
api_specs:
- filename: querya-io-admin-api-openapi.yml
  format: yaml
  label: Querya Admin API
  slug: querya-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-admin-api-openapi.yml
- filename: querya-io-agent-api-openapi.yml
  format: yaml
  label: Querya Agent API
  slug: querya-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-agent-api-openapi.yml
- filename: querya-io-automation-api-openapi.yml
  format: yaml
  label: Querya Automation API
  slug: querya-io-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-automation-api-openapi.yml
- filename: querya-io-billing-api-openapi.yml
  format: yaml
  label: Querya Billing API
  slug: querya-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-billing-api-openapi.yml
- filename: querya-io-changelog-api-openapi.yml
  format: yaml
  label: Querya Changelog API
  slug: querya-io-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-changelog-api-openapi.yml
- filename: querya-io-connect-api-openapi.yml
  format: yaml
  label: Querya Connect API
  slug: querya-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-connect-api-openapi.yml
- filename: querya-io-connectors-api-openapi.yml
  format: yaml
  label: Querya Connectors API
  slug: querya-io-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-connectors-api-openapi.yml
- filename: querya-io-health-api-openapi.yml
  format: yaml
  label: Querya Health API
  slug: querya-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-health-api-openapi.yml
- filename: querya-io-invites-api-openapi.yml
  format: yaml
  label: Querya Invites API
  slug: querya-io-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-invites-api-openapi.yml
- filename: querya-io-notifications-api-openapi.yml
  format: yaml
  label: Querya Notifications API
  slug: querya-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-notifications-api-openapi.yml
- filename: querya-io-onboarding-api-openapi.yml
  format: yaml
  label: Querya Onboarding API
  slug: querya-io-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-onboarding-api-openapi.yml
- filename: querya-io-panel-api-openapi.yml
  format: yaml
  label: Querya Panel API
  slug: querya-io-panel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-panel-api-openapi.yml
- filename: querya-io-site-api-openapi.yml
  format: yaml
  label: Querya Site API
  slug: querya-io-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querya-io/openapi/querya-io-site-api-openapi.yml
authorization_urls: []
description: ''
docs: https://querya.io/docs/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Querya Scopes
name_suffix: OAuth Scopes
note: 'Docs: "A write scope does not replace the account-level permission or per-change confirmation." Writes also need the Pro or Max plan.'
oauth_evidence: true
overview: 'Querya publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Querya API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Querya
provider_slug: querya-io
schemes: []
scope_count: 2
scope_names:
- ads.read
- ads.write
scopes:
- description: read reports and research keywords.
  flows: []
  scope: ads.read
- description: propose changes on eligible plans and enabled accounts.
  flows: []
  scope: ads.write
slug: querya-io-scopes
source_filename: querya-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://querya.io/docs/\ndocs: https://querya.io/docs/\napplies_to: MCP server (https://mcp.querya.io/mcp); the REST OpenAPI declares no oauth2 scheme\nauthorization_servers:\n- https://auth.querya.io\nmetadata: https://mcp.querya.io/.well-known/oauth-protected-resource\nscopes:\n- name: ads.read\n  description: read reports and research keywords.\n- name: ads.write\n  description: propose changes on eligible plans and enabled accounts.\nnote: \"Docs: \\\"A write scope does not replace the account-level permission or per-change confirmation.\\\" Writes also need the Pro or Max plan.\"\n"
source_yaml_url: https://artifacts.apis.io/querya-io/scopes/querya-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Google Ads
- Advertising
- Model Context Protocol
- AI Assistants
- Marketing
- WhatsApp
token_bound: false
token_urls: []
---
