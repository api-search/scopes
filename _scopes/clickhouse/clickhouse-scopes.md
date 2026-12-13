---
api_specs:
- filename: clickhouse-clickhouse-http-interface-api-openapi.yml
  format: yaml
  label: ClickHouse HTTP Interface API
  slug: clickhouse-clickhouse-http-interface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-clickhouse-http-interface-api-openapi.yml
- filename: clickhouse-ping-api-openapi.yml
  format: yaml
  label: ClickHouse Ping API
  slug: clickhouse-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-ping-api-openapi.yml
- filename: clickhouse-play-api-openapi.yml
  format: yaml
  label: ClickHouse Play API
  slug: clickhouse-play-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-play-api-openapi.yml
- filename: clickhouse-replicas-status-api-openapi.yml
  format: yaml
  label: ClickHouse Replicas Status API
  slug: clickhouse-replicas-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-replicas-status-api-openapi.yml
- filename: clickhouse-api-keys-api-openapi.yml
  format: yaml
  label: ClickHouse API keys API
  slug: clickhouse-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-api-keys-api-openapi.yml
- filename: clickhouse-backup-api-openapi.yml
  format: yaml
  label: ClickHouse Backup API
  slug: clickhouse-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-backup-api-openapi.yml
- filename: clickhouse-billing-api-openapi.yml
  format: yaml
  label: ClickHouse Billing API
  slug: clickhouse-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-billing-api-openapi.yml
- filename: clickhouse-clickpipes-api-openapi.yml
  format: yaml
  label: ClickHouse Click Pipes API
  slug: clickhouse-clickpipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-clickpipes-api-openapi.yml
- filename: clickhouse-clickstack-api-openapi.yml
  format: yaml
  label: ClickHouse Click Stack API
  slug: clickhouse-clickstack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-clickstack-api-openapi.yml
- filename: clickhouse-organization-api-openapi.yml
  format: yaml
  label: ClickHouse Organization API
  slug: clickhouse-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-organization-api-openapi.yml
- filename: clickhouse-postgres-api-openapi.yml
  format: yaml
  label: ClickHouse Postgres API
  slug: clickhouse-postgres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-postgres-api-openapi.yml
- filename: clickhouse-prometheus-api-openapi.yml
  format: yaml
  label: ClickHouse Prometheus API
  slug: clickhouse-prometheus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-prometheus-api-openapi.yml
- filename: clickhouse-role-management-api-openapi.yml
  format: yaml
  label: ClickHouse Role Management API
  slug: clickhouse-role-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-role-management-api-openapi.yml
- filename: clickhouse-service-api-openapi.yml
  format: yaml
  label: ClickHouse Service API
  slug: clickhouse-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-service-api-openapi.yml
- filename: clickhouse-udf-api-openapi.yml
  format: yaml
  label: ClickHouse UDF API
  slug: clickhouse-udf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-udf-api-openapi.yml
- filename: clickhouse-user-management-api-openapi.yml
  format: yaml
  label: ClickHouse User management API
  slug: clickhouse-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-user-management-api-openapi.yml
- filename: clickhouse-notifications-api-openapi.yml
  format: yaml
  label: ClickHouse Notifications API
  slug: clickhouse-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-notifications-api-openapi.yml
- filename: clickhouse-query-api-endpoints-api-openapi.yml
  format: yaml
  label: ClickHouse Query API endpoints API
  slug: clickhouse-query-api-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-query-api-endpoints-api-openapi.yml
- filename: clickhouse-saved-queries-api-openapi.yml
  format: yaml
  label: ClickHouse Saved queries API
  slug: clickhouse-saved-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-saved-queries-api-openapi.yml
- filename: clickhouse-snapshot-api-openapi.yml
  format: yaml
  label: ClickHouse Snapshot API
  slug: clickhouse-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clickhouse/openapi/clickhouse-snapshot-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: ClickHouse Scopes
name_suffix: OAuth Scopes
note: The ClickHouse Cloud REST API at api.clickhouse.cloud does NOT use OAuth — it declares a single securityScheme, HTTP Basic with an API key ID and secret, and therefore has no scopes. The only OAuth surface ClickHouse publishes is the remote MCP server, and the scopes below are read straight from its RFC 8414 / RFC 9728 discovery documents. Permissions on the REST API are expressed as key ROLES (developer / admin) rather than scopes; those are recorded here too because they are the closest equivalent a caller has to reason about.
oauth_evidence: true
overview: 'ClickHouse publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ClickHouse API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ClickHouse
provider_slug: clickhouse
schemes: []
scope_count: 5
scope_names:
- mcp:access
- clickstack:access
- openid
- profile
- email
scopes:
- description: Access the ClickHouse Cloud remote MCP server and its read-only tools
  flows: []
  scope: mcp:access
- description: Access ClickStack observability resources through the MCP server
  flows: []
  scope: clickstack:access
- description: Standard OpenID Connect scope — issue an ID token for the authenticated ClickHouse Cloud user
  flows: []
  scope: openid
- description: Standard OIDC scope — basic profile claims
  flows: []
  scope: profile
- description: Standard OIDC scope — email claim
  flows: []
  scope: email
slug: clickhouse-scopes
source_filename: clickhouse-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "specification: OAuth Scopes\nspecificationVersion: '0.1'\nprovider: ClickHouse\nproviderId: clickhouse\ngenerated: '2026-09-05'\nmethod: probed\nsource: >-\n  https://mcp.clickhouse.cloud/.well-known/oauth-authorization-server and\n  https://mcp.clickhouse.cloud/.well-known/oauth-protected-resource (+ the per-resource variant\n  /.well-known/oauth-protected-resource/mcp), all fetched anonymously on 2026-09-05 with HTTP 200\nnote: >-\n  The ClickHouse Cloud REST API at api.clickhouse.cloud does NOT use OAuth — it declares a single\n  securityScheme, HTTP Basic with an API key ID and secret, and therefore has no scopes. The only OAuth\n  surface ClickHouse publishes is the remote MCP server, and the scopes below are read straight from its\n  RFC 8414 / RFC 9728 discovery documents. Permissions on the REST API are expressed as key ROLES\n  (developer / admin) rather than scopes; those are recorded here too because they are the closest\n  equivalent a caller has to reason about.\n\
  oauth:\n  applies_to: https://mcp.clickhouse.cloud/mcp\n  issuer: https://mcp.clickhouse.cloud\n  authorization_endpoint: https://mcp.clickhouse.cloud/authorize\n  token_endpoint: https://mcp.clickhouse.cloud/token\n  registration_endpoint: https://mcp.clickhouse.cloud/register\n  grant_types_supported:\n    - authorization_code\n    - refresh_token\n  response_types_supported:\n    - code\n  code_challenge_methods_supported:\n    - S256\n  token_endpoint_auth_methods_supported:\n    - none\n  docs: https://clickhouse.com/docs/cloud/features/ai-ml/remote-mcp\nscope_count: 5\nscopes:\n  - name: 'mcp:access'\n    description: Access the ClickHouse Cloud remote MCP server and its read-only tools\n    resource: https://mcp.clickhouse.cloud/mcp\n  - name: 'clickstack:access'\n    description: Access ClickStack observability resources through the MCP server\n    resource: https://mcp.clickhouse.cloud\n  - name: openid\n    description: Standard OpenID Connect scope — issue an ID token for the\
  \ authenticated ClickHouse Cloud user\n  - name: profile\n    description: Standard OIDC scope — basic profile claims\n  - name: email\n    description: Standard OIDC scope — email claim\nrest_api_permissions:\n  model: role-per-key (not scopes)\n  scheme: basicAuth (HTTP Basic — key ID as username, key secret as password)\n  roles:\n    - name: developer\n      grants: read-only permissions for assigned services\n    - name: admin\n      grants: full read and write permissions\n  additional_controls:\n    - Per-key expiration\n    - Per-key IP allowlist (single IP or CIDR)\n    - Query API Endpoints require Organization Role `Member` (minimum) plus Service Role access to `Query Endpoints`\n  docs: https://clickhouse.com/docs/cloud/manage/openapi\n"
source_yaml_url: https://artifacts.apis.io/clickhouse/scopes/clickhouse-scopes.yml
summary_line: 5 scopes
tags:
- ClickHouse
- Analytics
- Cloud Database
- Column-Oriented
- Database
- OLAP
- Open Source
- Real-Time
- SQL
token_bound: false
token_urls: []
---
