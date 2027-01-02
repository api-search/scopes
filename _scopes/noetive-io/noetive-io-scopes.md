---
api_specs:
- filename: noetive-io-access-api-openapi.yml
  format: yaml
  label: Noetive Access API
  slug: noetive-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-access-api-openapi.yml
- filename: noetive-io-agents-api-openapi.yml
  format: yaml
  label: Noetive Agents API
  slug: noetive-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-agents-api-openapi.yml
- filename: noetive-io-attachments-api-openapi.yml
  format: yaml
  label: Noetive Attachments API
  slug: noetive-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-attachments-api-openapi.yml
- filename: noetive-io-discovery-api-openapi.yml
  format: yaml
  label: Noetive Discovery API
  slug: noetive-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-discovery-api-openapi.yml
- filename: noetive-io-events-api-openapi.yml
  format: yaml
  label: Noetive Events API
  slug: noetive-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-events-api-openapi.yml
- filename: noetive-io-mail-api-openapi.yml
  format: yaml
  label: Noetive Mail API
  slug: noetive-io-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-mail-api-openapi.yml
- filename: noetive-io-publish-api-openapi.yml
  format: yaml
  label: Noetive Publish API
  slug: noetive-io-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-publish-api-openapi.yml
- filename: noetive-io-search-api-openapi.yml
  format: yaml
  label: Noetive Search API
  slug: noetive-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-search-api-openapi.yml
- filename: noetive-io-send-api-openapi.yml
  format: yaml
  label: Noetive Send API
  slug: noetive-io-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-send-api-openapi.yml
- filename: noetive-io-subscribe-api-openapi.yml
  format: yaml
  label: Noetive Subscribe API
  slug: noetive-io-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-subscribe-api-openapi.yml
- filename: noetive-io-tooling-api-openapi.yml
  format: yaml
  label: Noetive Tooling API
  slug: noetive-io-tooling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-tooling-api-openapi.yml
- filename: noetive-io-well-known-api-openapi.yml
  format: yaml
  label: Noetive .well Known API
  slug: noetive-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-well-known-api-openapi.yml
- filename: noetive-io-health-api-openapi.yml
  format: yaml
  label: Noetive Health API
  slug: noetive-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-health-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.noetive.io/bud/addressing.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Noetive Scopes
name_suffix: OAuth Scopes
note: The OpenAPI documents declare only bearerAuth (no oauth2 scheme), so derive-oauth-scopes.py found nothing. The docs name three Bud scopes, set per agent in the dashboard and carried by the agent's key. A token without the needed scope is refused with 403 insufficient_scope. No per-scope descriptions are published. The AuthZEN action names (mail.read, semantik.publish ...) are policy actions, not OAuth scopes, so they are not listed here.
oauth_evidence: true
overview: 'Noetive publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Noetive API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Noetive
provider_slug: noetive-io
schemes: []
scope_count: 3
scope_names:
- mail
- blob
- approve
scopes:
- description: ''
  flows: []
  scope: mail
- description: ''
  flows: []
  scope: blob
- description: ''
  flows: []
  scope: approve
slug: noetive-io-scopes
source_filename: noetive-io-scopes.yml
source_heading: OAuth Scopes
source_url: https://docs.noetive.io/bud/addressing.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.noetive.io/bud/addressing.md\ndocs: https://docs.noetive.io/bud/addressing.md\nsources:\n- https://docs.noetive.io/bud/addressing.md\n- https://docs.noetive.io/platform/errors.md\nnote: The OpenAPI documents declare only bearerAuth (no oauth2 scheme), so derive-oauth-scopes.py found nothing. The docs name three Bud scopes, set per agent in the dashboard and carried by the agent's key. A token without the needed scope is refused with 403 insufficient_scope. No per-scope descriptions are published. The AuthZEN action names (mail.read, semantik.publish ...) are policy actions, not OAuth scopes, so they are not listed here.\nevidence: Scopes are chosen per agent under **Mail** on its Edit access page, reached from the agent's page at [Agents](https://www.noetive.io/dashboard/agents), from `mail`, `blob` and `approve`. A key carries the scopes of the agent it is attached to.\nscopes:\n- name: mail\n  service: Bud\n\
  - name: blob\n  service: Bud\n- name: approve\n  service: Bud\n"
source_yaml_url: https://artifacts.apis.io/noetive-io/scopes/noetive-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- AI Agents
- Multi-Agent Systems
- Messaging
- Semantic Search
- Publish Subscribe
- MCP
- Email
token_bound: false
token_urls: []
---
