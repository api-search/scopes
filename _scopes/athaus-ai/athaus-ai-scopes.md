---
api_specs:
- filename: athaus-ai-public-api-openapi.yml
  format: yaml
  label: Athaus Public API
  slug: athaus-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-public-api-openapi.yml
- filename: athaus-ai-api-keys-api-openapi.yml
  format: yaml
  label: Athaus API Keys API
  slug: athaus-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-api-keys-api-openapi.yml
- filename: athaus-ai-automations-api-openapi.yml
  format: yaml
  label: Athaus Automations API
  slug: athaus-ai-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-automations-api-openapi.yml
- filename: athaus-ai-contacts-api-openapi.yml
  format: yaml
  label: Athaus Contacts API
  slug: athaus-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-contacts-api-openapi.yml
- filename: athaus-ai-events-api-openapi.yml
  format: yaml
  label: Athaus Events API
  slug: athaus-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-events-api-openapi.yml
- filename: athaus-ai-files-api-openapi.yml
  format: yaml
  label: Athaus Files API
  slug: athaus-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-files-api-openapi.yml
- filename: athaus-ai-inquiries-api-openapi.yml
  format: yaml
  label: Athaus Inquiries API
  slug: athaus-ai-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-inquiries-api-openapi.yml
- filename: athaus-ai-listings-api-openapi.yml
  format: yaml
  label: Athaus Listings API
  slug: athaus-ai-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-listings-api-openapi.yml
- filename: athaus-ai-me-api-openapi.yml
  format: yaml
  label: Athaus Me API
  slug: athaus-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-me-api-openapi.yml
- filename: athaus-ai-projects-api-openapi.yml
  format: yaml
  label: Athaus Projects API
  slug: athaus-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-projects-api-openapi.yml
- filename: athaus-ai-proposals-api-openapi.yml
  format: yaml
  label: Athaus Proposals API
  slug: athaus-ai-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-proposals-api-openapi.yml
- filename: athaus-ai-test-mode-api-openapi.yml
  format: yaml
  label: Athaus Test mode API
  slug: athaus-ai-test-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-test-mode-api-openapi.yml
- filename: athaus-ai-viewings-api-openapi.yml
  format: yaml
  label: Athaus Viewings API
  slug: athaus-ai-viewings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-viewings-api-openapi.yml
- filename: athaus-ai-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Athaus Webhook Endpoints API
  slug: athaus-ai-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-webhook-endpoints-api-openapi.yml
- filename: athaus-ai-webhooks-api-openapi.yml
  format: yaml
  label: Athaus Webhooks API
  slug: athaus-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athaus-ai/openapi/athaus-ai-webhooks-api-openapi.yml
authorization_urls:
- https://www.athaus.ai/api/auth/oauth2/authorize
description: ''
docs: https://docs.athaus.ai/mcp/werkzeuge/suche#server-anmeldung
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Athaus Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Athaus publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Athaus API on a user''s behalf.


  Tokens are issued from https://www.athaus.ai/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Athaus
provider_slug: athaus-ai
schemes:
- description: 'Sign-in of a person at the search MCP server https://mcp.athaus.ai/mcp, which asks for exactly these scopes. No operation of this document needs it: the catalog is open and /v1 takes an API key.'
  flows:
  - authorizationUrl: https://www.athaus.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://www.athaus.ai/api/auth/oauth2/token
  name: OAuth2
  source: openapi/athaus-ai-openapi.yml
scope_count: 3
scope_names:
- anfragen
- suchauftraege
- suchen
scopes:
- description: Prepare inquiries and viewings to providers and decide matches. Nothing goes to a provider before the person's click.
  flows:
  - authorizationCode
  scope: anfragen
- description: Create and change saved searches, favourites and the search profile.
  flows:
  - authorizationCode
  scope: suchauftraege
- description: Search the catalog and read listings, saved searches, matches and the person's own inquiries.
  flows:
  - authorizationCode
  scope: suchen
slug: athaus-ai-scopes
source_filename: athaus-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/athaus-ai-openapi.yml; https://docs.athaus.ai/mcp/werkzeuge/suche.md; https://docs.athaus.ai/api/v1/anmeldung.md\nschemes:\n- name: OAuth2\n  source: openapi/athaus-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.athaus.ai/api/auth/oauth2/authorize\n    tokenUrl: https://www.athaus.ai/api/auth/oauth2/token\n  description: 'Sign-in of a person at the search MCP server https://mcp.athaus.ai/mcp, which asks for exactly these scopes. No operation of this document needs it: the catalog is open and /v1 takes an\n    API key.'\nscopes:\n- scope: anfragen\n  description: Prepare inquiries and viewings to providers and decide matches. Nothing goes to a provider before the person's click.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/athaus-ai-openapi.yml\n  note: Off until the person switches it on on the consent page; the base right (suchen) is always on.\n- scope: suchauftraege\n\
  \  description: Create and change saved searches, favourites and the search profile.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/athaus-ai-openapi.yml\n- scope: suchen\n  description: Search the catalog and read listings, saved searches, matches and the person's own inquiries.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/athaus-ai-openapi.yml\ndocs: https://docs.athaus.ai/mcp/werkzeuge/suche#server-anmeldung\napi_key_scopes:\n  docs: https://docs.athaus.ai/api/v1/anmeldung#scopes\n  note: /v1 API keys are not OAuth tokens; they carry a scope and a per-resource level (none, read, write) chosen when the key is created in the app.\n  scopes:\n  - scope: read\n    description: reads\n  - scope: propose\n    description: creates, changes and deletes in the office, and prepares messages to people who inquired\n  - scope: approve\n    description: lets a message go out without a person saying yes\n  - scope: decide\n    description: approves or rejects proposals through\
  \ POST /v1/proposals/{id}/approve and /reject (applies only at /v1)\n  resources: listings, contacts, inquiries, ... (contacts, webhookEndpoints and apiKeys only for keys created by the management)\n"
source_yaml_url: https://artifacts.apis.io/athaus-ai/scopes/athaus-ai-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Real Estate
- Property Search
- Germany
- MCP
- AI Agents
- Listings
- Webhook
- Company
token_bound: false
token_urls:
- https://www.athaus.ai/api/auth/oauth2/token
---
