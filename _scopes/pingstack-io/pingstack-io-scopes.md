---
api_specs:
- filename: pingstack-io-openapi-generated.yml
  format: yaml
  label: Pingstack REST API
  slug: pingstack-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingstack-io/openapi/_ae-authored/pingstack-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.pingstack.io/api/authentication/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Pingstack Scopes
name_suffix: OAuth Scopes
note: Scopes apply to psa_ API keys (REST and MCP) and to OAuth connections approved for MCP clients; effective permission is the intersection of scopes, current role and grant validity.
oauth_evidence: true
overview: 'Pingstack publishes 23 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pingstack API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pingstack
provider_slug: pingstack-io
schemes: []
scope_count: 23
scope_names:
- account:read
- checks:read
- checks:history
- incidents:read
- notification_groups:read
- members:read
- dashboards:read
- checks:create
- checks:update
- checks:ping_urls
- checks:pause
- checks:delete
- notification_groups:assign
- notification_groups:manage
- notification_groups:delete
- dashboards:create
- dashboards:update
- dashboards:assign
- dashboards:publish
- dashboards:unpublish
- dashboards:delete
- incidents:update
- webhooks:manage
scopes:
- description: Capabilities and billing guidance
  flows: []
  scope: account:read
- description: List/read safe check configuration
  flows: []
  scope: checks:read
- description: History, runs, metrics and uptime
  flows: []
  scope: checks:history
- description: Incident causes and timing
  flows: []
  scope: incidents:read
- description: List groups with their members and rosters, and list rosters
  flows: []
  scope: notification_groups:read
- description: List account members with names, email addresses and roles
  flows: []
  scope: members:read
- description: List/read dashboards and existing public URLs of already-published dashboards
  flows: []
  scope: dashboards:read
- description: Create supported checks
  flows: []
  scope: checks:create
- description: Update supported check fields
  flows: []
  scope: checks:update
- description: Retrieve secret heartbeat URLs
  flows: []
  scope: checks:ping_urls
- description: Pause and resume checks over MCP; REST pauses with checks:update
  flows: []
  scope: checks:pause
- description: Permanently delete checks
  flows: []
  scope: checks:delete
- description: Assign existing groups to checks, one at a time or in bulk
  flows: []
  scope: notification_groups:assign
- description: Create and rename groups and set their members and rosters
  flows: []
  scope: notification_groups:manage
- description: Permanently delete groups
  flows: []
  scope: notification_groups:delete
- description: Create private custom dashboards
  flows: []
  scope: dashboards:create
- description: Update custom dashboards and their sections
  flows: []
  scope: dashboards:update
- description: Attach/detach/reorder checks
  flows: []
  scope: dashboards:assign
- description: Publish custom dashboards as status pages
  flows: []
  scope: dashboards:publish
- description: Take a published dashboard offline
  flows: []
  scope: dashboards:unpublish
- description: Permanently delete private custom dashboards
  flows: []
  scope: dashboards:delete
- description: Post incident status updates
  flows: []
  scope: incidents:update
- description: Create/delete event subscriptions and read sample events (REST only)
  flows: []
  scope: webhooks:manage
slug: pingstack-io-scopes
source_filename: pingstack-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.pingstack.io/api/authentication/\ndocs: https://docs.pingstack.io/api/authentication/\nscopes:\n- name: account:read\n  description: Capabilities and billing guidance\n  sensitive: false\n- name: checks:read\n  description: List/read safe check configuration\n  sensitive: false\n- name: checks:history\n  description: History, runs, metrics and uptime\n  sensitive: false\n- name: incidents:read\n  description: Incident causes and timing\n  sensitive: false\n- name: notification_groups:read\n  description: List groups with their members and rosters, and list rosters\n  sensitive: false\n- name: members:read\n  description: List account members with names, email addresses and roles\n  sensitive: false\n- name: dashboards:read\n  description: List/read dashboards and existing public URLs of already-published dashboards\n  sensitive: false\n- name: checks:create\n  description: Create supported checks\n  sensitive:\
  \ false\n- name: checks:update\n  description: Update supported check fields\n  sensitive: false\n- name: checks:ping_urls\n  description: Retrieve secret heartbeat URLs\n  sensitive: true\n- name: checks:pause\n  description: Pause and resume checks over MCP; REST pauses with checks:update\n  sensitive: true\n- name: checks:delete\n  description: Permanently delete checks\n  sensitive: true\n- name: notification_groups:assign\n  description: Assign existing groups to checks, one at a time or in bulk\n  sensitive: false\n- name: notification_groups:manage\n  description: Create and rename groups and set their members and rosters\n  sensitive: false\n- name: notification_groups:delete\n  description: Permanently delete groups\n  sensitive: true\n- name: dashboards:create\n  description: Create private custom dashboards\n  sensitive: false\n- name: dashboards:update\n  description: Update custom dashboards and their sections\n  sensitive: false\n- name: dashboards:assign\n  description:\
  \ Attach/detach/reorder checks\n  sensitive: false\n- name: dashboards:publish\n  description: Publish custom dashboards as status pages\n  sensitive: false\n- name: dashboards:unpublish\n  description: Take a published dashboard offline\n  sensitive: true\n- name: dashboards:delete\n  description: Permanently delete private custom dashboards\n  sensitive: true\n- name: incidents:update\n  description: Post incident status updates\n  sensitive: false\n- name: webhooks:manage\n  description: Create/delete event subscriptions and read sample events (REST only)\n  sensitive: false\nnote: Scopes apply to psa_ API keys (REST and MCP) and to OAuth connections approved for MCP clients; effective permission is the intersection of scopes, current role and grant validity.\n"
source_yaml_url: https://artifacts.apis.io/pingstack-io/scopes/pingstack-io-scopes.yml
summary_line: 23 scopes
tags:
- Company
- Monitoring
- Uptime Monitoring
- Cron Job Monitoring
- SSL Monitoring
- Status Pages
- Alerting
- Incident Management
- MCP
- DevOps
token_bound: false
token_urls: []
---
