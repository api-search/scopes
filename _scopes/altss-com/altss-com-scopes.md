---
api_specs:
- filename: altss-com-commercial-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Commercial Catalog.json API
  slug: altss-com-commercial-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-commercial-catalog-json-api-openapi.yml
- filename: altss-com-console-authorization-api-openapi.yml
  format: yaml
  label: Altss Console authorization API
  slug: altss-com-console-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-authorization-api-openapi.yml
- filename: altss-com-console-mcp-api-openapi.yml
  format: yaml
  label: Altss Console MCP API
  slug: altss-com-console-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-mcp-api-openapi.yml
- filename: altss-com-console-rest-api-openapi.yml
  format: yaml
  label: Altss Console REST API
  slug: altss-com-console-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-console-rest-api-openapi.yml
- filename: altss-com-data-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Data Catalog.json API
  slug: altss-com-data-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-data-catalog-json-api-openapi.yml
- filename: altss-com-public-api-openapi.yml
  format: yaml
  label: Altss Public API
  slug: altss-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-public-api-openapi.yml
- filename: altss-com-public-profile-batch-reads-api-openapi.yml
  format: yaml
  label: Altss Public profile batch reads API
  slug: altss-com-public-profile-batch-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-public-profile-batch-reads-api-openapi.yml
- filename: altss-com-sandbox-api-openapi.yml
  format: yaml
  label: Altss Sandbox API
  slug: altss-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-sandbox-api-openapi.yml
- filename: altss-com-schemas-api-openapi.yml
  format: yaml
  label: Altss Schemas API
  slug: altss-com-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-schemas-api-openapi.yml
- filename: altss-com-task-catalog-json-api-openapi.yml
  format: yaml
  label: Altss Task Catalog.json API
  slug: altss-com-task-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altss-com/openapi/altss-com-task-catalog-json-api-openapi.yml
authorization_urls:
- https://console.altss.com/v1/console/agent-auth/authorize
description: ''
docs: ''
flows:
- authorizationCode
- x-altss-claim
- x-jwt-bearer
kind: oauth-scopes
layout: scope
method: derived
name: Altss Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Altss publishes 1 OAuth 2.0 scope via the authorizationCode, x-altss-claim, and x-jwt-bearer flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Altss API on a user''s behalf.


  Tokens are issued from https://console.altss.com/v1/console/agent-auth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Altss
provider_slug: altss-com
schemes:
- description: Public-client authorization code with mandatory S256 PKCE and HTTPS Client ID Metadata Documents. Only the exact MCP resource is supported. Explicit fresh human consent selects the organization and credential limits. Opaque tokens expire within one hour; no refresh, assertion or rotation. This scheme does not authorize REST operations. Generic clients must support CIMD, the resource parameter and issuer/state validation in addition to this OpenAPI flow.
  flows:
  - authorizationUrl: https://console.altss.com/v1/console/agent-auth/authorize
    flow: authorizationCode
    tokenUrl: https://console.altss.com/v1/console/agent-auth/token
  name: ConsoleMcpOAuth2
  source: openapi/altss-com-openapi.json
- description: Console-issued bearer credential acquired through the implemented user-claimed service_auth grant or its one-time Console-issued JWT assertion rotation. These are explicitly named specification extensions, not standard authorization-code, client-credentials or device flows. Follow the authoritative auth.md guide; extension support is optional to clients.
  flows:
  - flow: x-altss-claim
    tokenUrl: https://console.altss.com/v1/console/agent-auth/token
  - flow: x-jwt-bearer
    tokenUrl: https://console.altss.com/v1/console/agent-auth/token
  name: ConsoleAgentGrant
  source: openapi/altss-com-openapi.json
scope_count: 1
scope_names:
- company.read
scopes:
- description: Read the eligible Console catalog and the organization's purchased results; request qualified financial-research quotes and explicitly authorized executions, subject to approved channels, current terms, data rights, credential limits and confirmed funding. This scope does not grant unrestricted private data or authorize a purchase.
  flows:
  - authorizationCode
  - x-altss-claim
  - x-jwt-bearer
  scope: company.read
slug: altss-com-scopes
source_filename: altss-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/altss-com-openapi.json\nschemes:\n- name: ConsoleMcpOAuth2\n  source: openapi/altss-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://console.altss.com/v1/console/agent-auth/authorize\n    tokenUrl: https://console.altss.com/v1/console/agent-auth/token\n  description: Public-client authorization code with mandatory S256 PKCE and HTTPS Client ID\n    Metadata Documents. Only the exact MCP resource is supported. Explicit fresh human consent\n    selects the organization and credential limits. Opaque tokens expire within one hour; no\n    refresh, assertion or rotation. This scheme does not authorize REST operations. Generic\n    clients must support CIMD, the resource parameter and issuer/state validation in addition\n    to this OpenAPI flow.\n- name: ConsoleAgentGrant\n  source: openapi/altss-com-openapi.json\n  flows:\n  - flow: x-altss-claim\n    tokenUrl: https://console.altss.com/v1/console/agent-auth/token\n\
  \  - flow: x-jwt-bearer\n    tokenUrl: https://console.altss.com/v1/console/agent-auth/token\n  description: Console-issued bearer credential acquired through the implemented user-claimed\n    service_auth grant or its one-time Console-issued JWT assertion rotation. These are explicitly\n    named specification extensions, not standard authorization-code, client-credentials or device\n    flows. Follow the authoritative auth.md guide; extension support is optional to clients.\nscopes:\n- scope: company.read\n  description: Read the eligible Console catalog and the organization's purchased results; request\n    qualified financial-research quotes and explicitly authorized executions, subject to approved\n    channels, current terms, data rights, credential limits and confirmed funding. This scope\n    does not grant unrestricted private data or authorize a purchase.\n  flows:\n  - authorizationCode\n  - x-altss-claim\n  - x-jwt-bearer\n  sources:\n  - openapi/altss-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/altss-com/scopes/altss-com-scopes.yml
summary_line: 1 scope · authorizationCode/x-altss-claim/x-jwt-bearer
tags:
- Company
- Private-Market
- Data Intelligence
- Investor
- Private Markets
- Family Offices
- Institutional Investors
- Investor Research
- MCP
token_bound: false
token_urls:
- https://console.altss.com/v1/console/agent-auth/token
---
