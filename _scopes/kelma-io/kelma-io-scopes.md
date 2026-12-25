---
api_specs:
- filename: kelma-io-account-api-openapi.yml
  format: yaml
  label: Kelma Account API
  slug: kelma-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-account-api-openapi.yml
- filename: kelma-io-applications-api-openapi.yml
  format: yaml
  label: Kelma Applications API
  slug: kelma-io-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-applications-api-openapi.yml
- filename: kelma-io-backups-api-openapi.yml
  format: yaml
  label: Kelma Backups API
  slug: kelma-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-backups-api-openapi.yml
- filename: kelma-io-cache-performance-api-openapi.yml
  format: yaml
  label: Kelma Cache & performance API
  slug: kelma-io-cache-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-cache-performance-api-openapi.yml
- filename: kelma-io-collaborators-api-openapi.yml
  format: yaml
  label: Kelma Collaborators API
  slug: kelma-io-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-collaborators-api-openapi.yml
- filename: kelma-io-credentials-api-openapi.yml
  format: yaml
  label: Kelma Credentials API
  slug: kelma-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-credentials-api-openapi.yml
- filename: kelma-io-cron-jobs-api-openapi.yml
  format: yaml
  label: Kelma Cron jobs API
  slug: kelma-io-cron-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-cron-jobs-api-openapi.yml
- filename: kelma-io-databases-api-openapi.yml
  format: yaml
  label: Kelma Databases API
  slug: kelma-io-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-databases-api-openapi.yml
- filename: kelma-io-dns-api-openapi.yml
  format: yaml
  label: Kelma DNS API
  slug: kelma-io-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-dns-api-openapi.yml
- filename: kelma-io-domains-api-openapi.yml
  format: yaml
  label: Kelma Domains API
  slug: kelma-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-domains-api-openapi.yml
- filename: kelma-io-git-api-openapi.yml
  format: yaml
  label: Kelma Git API
  slug: kelma-io-git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-git-api-openapi.yml
- filename: kelma-io-monitoring-reports-api-openapi.yml
  format: yaml
  label: Kelma Monitoring & reports API
  slug: kelma-io-monitoring-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-monitoring-reports-api-openapi.yml
- filename: kelma-io-push-to-live-api-openapi.yml
  format: yaml
  label: Kelma Push to live API
  slug: kelma-io-push-to-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-push-to-live-api-openapi.yml
- filename: kelma-io-redirects-api-openapi.yml
  format: yaml
  label: Kelma Redirects API
  slug: kelma-io-redirects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-redirects-api-openapi.yml
- filename: kelma-io-security-api-openapi.yml
  format: yaml
  label: Kelma Security API
  slug: kelma-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-security-api-openapi.yml
- filename: kelma-io-sites-api-openapi.yml
  format: yaml
  label: Kelma Sites API
  slug: kelma-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-sites-api-openapi.yml
- filename: kelma-io-terminal-api-openapi.yml
  format: yaml
  label: Kelma Terminal API
  slug: kelma-io-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-terminal-api-openapi.yml
- filename: kelma-io-wordpress-api-openapi.yml
  format: yaml
  label: Kelma Word Press API
  slug: kelma-io-wordpress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kelma-io/openapi/kelma-io-wordpress-api-openapi.yml
authorization_urls: []
description: Kelma calls these "abilities". The same names apply to API tokens created in the Kelma Panel (Profile → API tokens) and to the OAuth 2.1 scopes granted to MCP clients on the consent screen. The OpenAPI does not declare an oauth2 securityScheme (it uses bearerAuth); scopes_supported was read from the provider's documented authorization server metadata (HTTP 200), and each endpoint's ability is stated in its description ("**Ability:** `backups:write`") and in https://api.kelma.io/llms.txt.
docs: https://kelma.io/knowledge-base/kelma-api-and-api-tokens/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Kelma Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Kelma publishes 34 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kelma API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kelma
provider_slug: kelma-io
schemes: []
scope_count: 34
scope_names:
- sites:read
- sites:write
- sites:delete
- wordpress:read
- wordpress:write
- domains:read
- domains:write
- dns:read
- dns:write
- databases:read
- databases:write
- backups:read
- backups:write
- backups:download
- backups:restore
- push:read
- push:write
- git:read
- git:write
- cache:purge
- security:read
- security:write
- cron:read
- cron:write
- redirects:read
- redirects:write
- monitoring:read
- monitoring:write
- collaborators:read
- collaborators:write
- terminal:run
- credentials:read
- credentials:write
- account:read
scopes:
- description: ''
  flows: []
  scope: sites:read
- description: ''
  flows: []
  scope: sites:write
- description: ''
  flows: []
  scope: sites:delete
- description: ''
  flows: []
  scope: wordpress:read
- description: ''
  flows: []
  scope: wordpress:write
- description: ''
  flows: []
  scope: domains:read
- description: ''
  flows: []
  scope: domains:write
- description: ''
  flows: []
  scope: dns:read
- description: ''
  flows: []
  scope: dns:write
- description: ''
  flows: []
  scope: databases:read
- description: ''
  flows: []
  scope: databases:write
- description: ''
  flows: []
  scope: backups:read
- description: ''
  flows: []
  scope: backups:write
- description: ''
  flows: []
  scope: backups:download
- description: ''
  flows: []
  scope: backups:restore
- description: ''
  flows: []
  scope: push:read
- description: ''
  flows: []
  scope: push:write
- description: ''
  flows: []
  scope: git:read
- description: ''
  flows: []
  scope: git:write
- description: ''
  flows: []
  scope: cache:purge
- description: ''
  flows: []
  scope: security:read
- description: ''
  flows: []
  scope: security:write
- description: ''
  flows: []
  scope: cron:read
- description: ''
  flows: []
  scope: cron:write
- description: ''
  flows: []
  scope: redirects:read
- description: ''
  flows: []
  scope: redirects:write
- description: ''
  flows: []
  scope: monitoring:read
- description: ''
  flows: []
  scope: monitoring:write
- description: ''
  flows: []
  scope: collaborators:read
- description: ''
  flows: []
  scope: collaborators:write
- description: ''
  flows: []
  scope: terminal:run
- description: ''
  flows: []
  scope: credentials:read
- description: ''
  flows: []
  scope: credentials:write
- description: ''
  flows: []
  scope: account:read
slug: kelma-io-scopes
source_filename: kelma-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://api.kelma.io/.well-known/oauth-authorization-server\ndocs: https://kelma.io/knowledge-base/kelma-api-and-api-tokens/\ndescription: >-\n  Kelma calls these \"abilities\". The same names apply to API tokens created in the\n  Kelma Panel (Profile → API tokens) and to the OAuth 2.1 scopes granted to MCP clients\n  on the consent screen. The OpenAPI does not declare an oauth2 securityScheme (it uses\n  bearerAuth); scopes_supported was read from the provider's documented authorization\n  server metadata (HTTP 200), and each endpoint's ability is stated in its description\n  (\"**Ability:** `backups:write`\") and in https://api.kelma.io/llms.txt.\npresets:\n- name: Read only\n  description: See sites, settings, backups, logs and reports. It cannot change anything.\n- name: Recommended\n  description: Read everything, take backups and clear caches. It cannot delete, restore or push.\n- name: Full access\n  description: Everything\
  \ you can do in the panel, including restores, pushes, DNS changes and deleting sites.\npresets_source: https://kelma.io/knowledge-base/connect-ai-assistants-to-kelma-with-mcp/\ndestructive_abilities_note: \"Some abilities can overwrite or delete data, such as backups:restore, push:write, sites:delete and terminal:run. Only give them to tools you trust.\"\nscopes:\n- name: sites:read\n- name: sites:write\n- name: sites:delete\n- name: wordpress:read\n- name: wordpress:write\n- name: domains:read\n- name: domains:write\n- name: dns:read\n- name: dns:write\n- name: databases:read\n- name: databases:write\n- name: backups:read\n- name: backups:write\n- name: backups:download\n- name: backups:restore\n- name: push:read\n- name: push:write\n- name: git:read\n- name: git:write\n- name: cache:purge\n- name: security:read\n- name: security:write\n- name: cron:read\n- name: cron:write\n- name: redirects:read\n- name: redirects:write\n- name: monitoring:read\n- name: monitoring:write\n- name: collaborators:read\n\
  - name: collaborators:write\n- name: terminal:run\n- name: credentials:read\n- name: credentials:write\n- name: account:read\n"
source_yaml_url: https://artifacts.apis.io/kelma-io/scopes/kelma-io-scopes.yml
summary_line: 34 scopes
tags:
- Company
- WordPress
- WooCommerce
- Hosting
- Cloud
- MCP
- Middle East
- AI Agents
token_bound: false
token_urls: []
---
