---
api_specs:
- filename: simplepush-openapi-generated.yml
  format: yaml
  label: Simplepush API
  slug: simplepush-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplepush/openapi/_ae-authored/simplepush-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://developer.simplepu.sh/guide/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Simplepush Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Simplepush publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Simplepush API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Simplepush
provider_slug: simplepush
schemes: []
scope_count: 4
scope_names:
- send
- read
- files:read
- org:admin
scopes:
- description: Sending tasks and notifications.
  flows: []
  scope: send
- description: Answers and queries.
  flows: []
  scope: read
- description: Downloading photos and files.
  flows: []
  scope: files:read
- description: Advertised in the authorization server metadata scopes_supported; not described in the docs.
  flows: []
  scope: org:admin
slug: simplepush-scopes
source_filename: simplepush-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Simplepush OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://api.simplepu.sh/.well-known/oauth-authorization-server\ndocs: https://developer.simplepu.sh/guide/mcp-server\nscopes:\n- name: send\n  description: Sending tasks and notifications.\n- name: read\n  description: Answers and queries.\n- name: files:read\n  description: Downloading photos and files.\n- name: org:admin\n  description: Advertised in the authorization server metadata scopes_supported; not described in the docs.\n"
source_yaml_url: https://artifacts.apis.io/simplepush/scopes/simplepush-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Push Notifications
- Mobile
- Field Service Management
- Task
- Workflow Automation
- MCP
- Messaging
token_bound: false
token_urls: []
---
