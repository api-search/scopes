---
api_specs:
- filename: vpsnet-com-account-api-openapi.yml
  format: yaml
  label: VPSnet Account API
  slug: vpsnet-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-account-api-openapi.yml
- filename: vpsnet-com-ai-assistant-api-openapi.yml
  format: yaml
  label: VPSnet AI Assistant API
  slug: vpsnet-com-ai-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-ai-assistant-api-openapi.yml
- filename: vpsnet-com-ai-connections-api-openapi.yml
  format: yaml
  label: VPSnet AI connections API
  slug: vpsnet-com-ai-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-ai-connections-api-openapi.yml
- filename: vpsnet-com-certificates-api-openapi.yml
  format: yaml
  label: VPSnet Certificates API
  slug: vpsnet-com-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-certificates-api-openapi.yml
- filename: vpsnet-com-dedicated-servers-api-openapi.yml
  format: yaml
  label: VPSnet Dedicated servers API
  slug: vpsnet-com-dedicated-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-dedicated-servers-api-openapi.yml
- filename: vpsnet-com-dns-api-openapi.yml
  format: yaml
  label: VPSnet DNS API
  slug: vpsnet-com-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-dns-api-openapi.yml
- filename: vpsnet-com-domains-api-openapi.yml
  format: yaml
  label: VPSnet Domains API
  slug: vpsnet-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-domains-api-openapi.yml
- filename: vpsnet-com-functions-api-openapi.yml
  format: yaml
  label: VPSnet Functions API
  slug: vpsnet-com-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-functions-api-openapi.yml
- filename: vpsnet-com-macro-payments-api-openapi.yml
  format: yaml
  label: VPSnet Macro payments API
  slug: vpsnet-com-macro-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-macro-payments-api-openapi.yml
- filename: vpsnet-com-micro-payments-api-openapi.yml
  format: yaml
  label: VPSnet Micro payments API
  slug: vpsnet-com-micro-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-micro-payments-api-openapi.yml
- filename: vpsnet-com-on-demand-servers-api-openapi.yml
  format: yaml
  label: VPSnet On-demand servers API
  slug: vpsnet-com-on-demand-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-on-demand-servers-api-openapi.yml
- filename: vpsnet-com-ordering-api-openapi.yml
  format: yaml
  label: VPSnet Ordering API
  slug: vpsnet-com-ordering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-ordering-api-openapi.yml
- filename: vpsnet-com-private-networking-api-openapi.yml
  format: yaml
  label: VPSnet Private networking API
  slug: vpsnet-com-private-networking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-private-networking-api-openapi.yml
- filename: vpsnet-com-public-api-openapi.yml
  format: yaml
  label: VPSnet Public API
  slug: vpsnet-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-public-api-openapi.yml
- filename: vpsnet-com-restore-api-openapi.yml
  format: yaml
  label: VPSnet Restore API
  slug: vpsnet-com-restore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-restore-api-openapi.yml
- filename: vpsnet-com-securitygroups-api-openapi.yml
  format: yaml
  label: VPSnet Security Groups API
  slug: vpsnet-com-securitygroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-securitygroups-api-openapi.yml
- filename: vpsnet-com-service-2fa-lock-api-openapi.yml
  format: yaml
  label: VPSnet Service 2FA lock API
  slug: vpsnet-com-service-2fa-lock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-service-2fa-lock-api-openapi.yml
- filename: vpsnet-com-service-files-api-openapi.yml
  format: yaml
  label: VPSnet Service files API
  slug: vpsnet-com-service-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-service-files-api-openapi.yml
- filename: vpsnet-com-services-api-openapi.yml
  format: yaml
  label: VPSnet Services API
  slug: vpsnet-com-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-services-api-openapi.yml
- filename: vpsnet-com-snapshots-api-openapi.yml
  format: yaml
  label: VPSnet Snapshots API
  slug: vpsnet-com-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vpsnet-com/openapi/vpsnet-com-snapshots-api-openapi.yml
authorization_urls:
- https://api.vpsnet.com/oauth/mcp/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: VPSnet Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'VPSnet publishes 19 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the VPSnet API on a user''s behalf.


  Tokens are issued from https://api.vpsnet.com/oauth/mcp/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: VPSnet
provider_slug: vpsnet-com
schemes:
- description: 'AI connection (MCP client) token issued by the VPSnet OAuth 2.1 authorization server, sent as `Authorization: Bearer vpsnet_...`. Discovery: /.well-known/oauth-authorization-server/oauth/mcp. A client registers dynamically (POST /oauth/mcp/register; public, or with a secret sent by HTTP Basic or in the form body), identifies itself by a client ID metadata document URL, or uses an application the customer created in the control panel (AI connections; client ID and secret, approvable only by that account). Every client must use S256 PKCE. A `resource` parameter, when sent, must equal the VPSnet MCP server address exactly; when omitted, that address is meant. The scope names offline_access, openid, profile and email are accepted and grant nothing; any other unknown scope is refused. The customer approves the connection in the control panel; it ends 30 days after approval. Access tokens last at most 15 minutes; refresh tokens rotate on every use and a replayed one revokes the
    whole connection.'
  flows:
  - authorizationUrl: https://api.vpsnet.com/oauth/mcp/authorize
    flow: authorizationCode
    tokenUrl: https://api.vpsnet.com/oauth/mcp/token
  name: mcpOAuth
  source: openapi/vpsnet-com-openapi.yml
scope_count: 19
scope_names:
- applications:manage
- applications:read
- functions:invoke
- functions:manage
- functions:read
- networking:manage
- networking:read
- orders:domains
- orders:read
- orders:servers
- services:manage
- services:read
- services:reinstall
- services:restore
- vm:diagnostics
- vm:exec
- vm:files
- vm:files:read
- vm:files:write
scopes:
- description: Install and manage applications on the selected services
  flows:
  - authorizationCode
  scope: applications:manage
- description: Read applications on the selected services
  flows:
  - authorizationCode
  scope: applications:read
- description: Run Functions with explicit usage-billing consent and a daily account-usage ceiling
  flows:
  - authorizationCode
  scope: functions:invoke
- description: Manage Firecracker Functions
  flows:
  - authorizationCode
  scope: functions:manage
- description: Read Firecracker Functions
  flows:
  - authorizationCode
  scope: functions:read
- description: Change account networking (no orders or payments)
  flows:
  - authorizationCode
  scope: networking:manage
- description: Read account networking
  flows:
  - authorizationCode
  scope: networking:read
- description: Register domains from balance within approved limits
  flows:
  - authorizationCode
  scope: orders:domains
- description: Inspect plans and purchase receipts on the same connection
  flows:
  - authorizationCode
  scope: orders:read
- description: Order servers from balance within approved limits
  flows:
  - authorizationCode
  scope: orders:servers
- description: Start, stop, restart and rename the selected services
  flows:
  - authorizationCode
  scope: services:manage
- description: Read the selected services
  flows:
  - authorizationCode
  scope: services:read
- description: Reinstall the selected server operating system
  flows:
  - authorizationCode
  scope: services:reinstall
- description: Restore or delete existing server snapshots
  flows:
  - authorizationCode
  scope: services:restore
- description: Inspect OS, processes, services, ports and containers with fixed diagnostics
  flows:
  - authorizationCode
  scope: vm:diagnostics
- description: Run commands as root on the selected Linux servers
  flows:
  - authorizationCode
  scope: vm:exec
- description: Read and write files on the selected Linux servers
  flows:
  - authorizationCode
  scope: vm:files
- description: Read files on selected Linux servers
  flows:
  - authorizationCode
  scope: vm:files:read
- description: Create and replace files on selected Linux servers
  flows:
  - authorizationCode
  scope: vm:files:write
slug: vpsnet-com-scopes
source_filename: vpsnet-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/vpsnet-com-openapi.yml\nschemes:\n- name: mcpOAuth\n  source: openapi/vpsnet-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.vpsnet.com/oauth/mcp/authorize\n    tokenUrl: https://api.vpsnet.com/oauth/mcp/token\n  description: 'AI connection (MCP client) token issued by the VPSnet OAuth 2.1 authorization\n    server, sent as `Authorization: Bearer vpsnet_...`. Discovery: /.well-known/oauth-authorization-server/oauth/mcp.\n    A client registers dynamically (POST /oauth/mcp/register; public, or with a secret sent\n    by HTTP Basic or in the form body), identifies itself by a client ID metadata document URL,\n    or uses an application the customer created in the control panel (AI connections; client\n    ID and secret, approvable only by that account). Every client must use S256 PKCE. A `resource`\n    parameter, when sent, must equal the VPSnet MCP server address exactly; when\
  \ omitted, that\n    address is meant. The scope names offline_access, openid, profile and email are accepted\n    and grant nothing; any other unknown scope is refused. The customer approves the connection\n    in the control panel; it ends 30 days after approval. Access tokens last at most 15 minutes;\n    refresh tokens rotate on every use and a replayed one revokes the whole connection.'\nscopes:\n- scope: applications:manage\n  description: Install and manage applications on the selected services\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: applications:read\n  description: Read applications on the selected services\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: functions:invoke\n  description: Run Functions with explicit usage-billing consent and a daily account-usage ceiling\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: functions:manage\n  description:\
  \ Manage Firecracker Functions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: functions:read\n  description: Read Firecracker Functions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: networking:manage\n  description: Change account networking (no orders or payments)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: networking:read\n  description: Read account networking\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: orders:domains\n  description: Register domains from balance within approved limits\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: orders:read\n  description: Inspect plans and purchase receipts on the same connection\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: orders:servers\n  description: Order servers from balance\
  \ within approved limits\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: services:manage\n  description: Start, stop, restart and rename the selected services\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: services:read\n  description: Read the selected services\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: services:reinstall\n  description: Reinstall the selected server operating system\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: services:restore\n  description: Restore or delete existing server snapshots\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: vm:diagnostics\n  description: Inspect OS, processes, services, ports and containers with fixed diagnostics\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: vm:exec\n  description:\
  \ Run commands as root on the selected Linux servers\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: vm:files\n  description: Read and write files on the selected Linux servers\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: vm:files:read\n  description: Read files on selected Linux servers\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n- scope: vm:files:write\n  description: Create and replace files on selected Linux servers\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vpsnet-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/vpsnet-com/scopes/vpsnet-com-scopes.yml
summary_line: 19 scopes · authorizationCode
tags:
- Cloud
- Hosting
- VPS
- Dedicated Servers
- Lithuania
token_bound: false
token_urls:
- https://api.vpsnet.com/oauth/mcp/token
---
