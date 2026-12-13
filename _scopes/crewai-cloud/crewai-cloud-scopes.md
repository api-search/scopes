---
api_specs:
- filename: crewai-amp-webhooks-asyncapi.yml
  format: yaml
  label: CrewAI AMP Webhook Streaming
  slug: crewai-amp-webhook-streaming
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/crewai-cloud/asyncapi/crewai-amp-webhooks-asyncapi.yml
- filename: crewai-cloud-blog-posts-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Blog Posts API
  slug: crewai-cloud-blog-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-blog-posts-api-openapi.yml
- filename: crewai-cloud-case-studies-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Case Studies API
  slug: crewai-cloud-case-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-case-studies-api-openapi.yml
- filename: crewai-cloud-events-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Events API
  slug: crewai-cloud-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-events-api-openapi.yml
- filename: crewai-cloud-health-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Health API
  slug: crewai-cloud-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-health-api-openapi.yml
- filename: crewai-cloud-webinars-api-openapi.yml
  format: yaml
  label: CrewAI Cloud Webinars API
  slug: crewai-cloud-webinars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crewai-cloud/openapi/crewai-cloud-webinars-api-openapi.yml
authorization_urls:
- https://crewai.com/api/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: CrewAI Cloud Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CrewAI Cloud publishes 9 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the CrewAI Cloud API on a user''s behalf.


  Tokens are issued from https://crewai.com/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CrewAI Cloud
provider_slug: crewai-cloud
schemes:
- description: OAuth 2.0 authorization code flow with scoped access
  flows:
  - authorizationUrl: https://crewai.com/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://crewai.com/api/oauth/token
  name: OAuth2
  source: openapi/crewai-cloud-blog-posts-api-openapi.yml
- description: OAuth 2.0 authorization code flow with scoped access
  flows:
  - authorizationUrl: https://crewai.com/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://crewai.com/api/oauth/token
  name: OAuth2
  source: openapi/crewai-cloud-case-studies-api-openapi.yml
- description: OAuth 2.0 authorization code flow with scoped access
  flows:
  - authorizationUrl: https://crewai.com/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://crewai.com/api/oauth/token
  name: OAuth2
  source: openapi/crewai-cloud-events-api-openapi.yml
- description: OAuth 2.0 authorization code flow with scoped access
  flows:
  - authorizationUrl: https://crewai.com/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://crewai.com/api/oauth/token
  name: OAuth2
  source: openapi/crewai-cloud-health-api-openapi.yml
- description: OAuth 2.0 authorization code flow with scoped access
  flows:
  - authorizationUrl: https://crewai.com/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://crewai.com/api/oauth/token
  name: OAuth2
  source: openapi/crewai-cloud-openapi.json
- description: OAuth 2.0 authorization code flow with scoped access
  flows:
  - authorizationUrl: https://crewai.com/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://crewai.com/api/oauth/token
  name: OAuth2
  source: openapi/crewai-cloud-webinars-api-openapi.yml
scope_count: 9
scope_names:
- api.read
- content.blog.read
- content.case-studies.read
- content.events.read
- content.webinars.read
- email
- mcp.tools.invoke
- openid
- profile
scopes:
- description: Read all public marketing JSON APIs
  flows:
  - authorizationCode
  scope: api.read
- description: Read blog posts via GET /api/blog-posts
  flows:
  - authorizationCode
  scope: content.blog.read
- description: Read case studies via GET /api/case-studies
  flows:
  - authorizationCode
  scope: content.case-studies.read
- description: Read events via GET /api/events
  flows:
  - authorizationCode
  scope: content.events.read
- description: Read webinars via GET /api/webinars
  flows:
  - authorizationCode
  scope: content.webinars.read
- description: Email address
  flows:
  - authorizationCode
  scope: email
- description: Invoke CrewAI MCP tools at POST /mcp
  flows:
  - authorizationCode
  scope: mcp.tools.invoke
- description: OpenID Connect identity
  flows:
  - authorizationCode
  scope: openid
- description: User profile claims
  flows:
  - authorizationCode
  scope: profile
slug: crewai-cloud-scopes
source_filename: crewai-cloud-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: derived\nsource: openapi/crewai-cloud-blog-posts-api-openapi.yml, openapi/crewai-cloud-case-studies-api-openapi.yml,\n  openapi/crewai-cloud-events-api-openapi.yml, openapi/crewai-cloud-health-api-openapi.yml,\n  openapi/crewai-cloud-openapi.json, openapi/crewai-cloud-webinars-api-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/crewai-cloud-blog-posts-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://crewai.com/api/oauth/authorize\n    tokenUrl: https://crewai.com/api/oauth/token\n  description: OAuth 2.0 authorization code flow with scoped access\n- name: OAuth2\n  source: openapi/crewai-cloud-case-studies-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://crewai.com/api/oauth/authorize\n    tokenUrl: https://crewai.com/api/oauth/token\n  description: OAuth 2.0 authorization code flow with scoped access\n- name: OAuth2\n  source: openapi/crewai-cloud-events-api-openapi.yml\n\
  \  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://crewai.com/api/oauth/authorize\n    tokenUrl: https://crewai.com/api/oauth/token\n  description: OAuth 2.0 authorization code flow with scoped access\n- name: OAuth2\n  source: openapi/crewai-cloud-health-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://crewai.com/api/oauth/authorize\n    tokenUrl: https://crewai.com/api/oauth/token\n  description: OAuth 2.0 authorization code flow with scoped access\n- name: OAuth2\n  source: openapi/crewai-cloud-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://crewai.com/api/oauth/authorize\n    tokenUrl: https://crewai.com/api/oauth/token\n  description: OAuth 2.0 authorization code flow with scoped access\n- name: OAuth2\n  source: openapi/crewai-cloud-webinars-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://crewai.com/api/oauth/authorize\n    tokenUrl: https://crewai.com/api/oauth/token\n\
  \  description: OAuth 2.0 authorization code flow with scoped access\nscopes:\n- scope: api.read\n  description: Read all public marketing JSON APIs\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/crewai-cloud-blog-posts-api-openapi.yml\n  - openapi/crewai-cloud-case-studies-api-openapi.yml\n  - openapi/crewai-cloud-events-api-openapi.yml\n  - openapi/crewai-cloud-health-api-openapi.yml\n  - openapi/crewai-cloud-openapi.json\n  - openapi/crewai-cloud-webinars-api-openapi.yml\n- scope: content.blog.read\n  description: Read blog posts via GET /api/blog-posts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/crewai-cloud-blog-posts-api-openapi.yml\n  - openapi/crewai-cloud-case-studies-api-openapi.yml\n  - openapi/crewai-cloud-events-api-openapi.yml\n  - openapi/crewai-cloud-health-api-openapi.yml\n  - openapi/crewai-cloud-openapi.json\n  - openapi/crewai-cloud-webinars-api-openapi.yml\n- scope: content.case-studies.read\n  description: Read case studies via GET /api/case-studies\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/crewai-cloud-blog-posts-api-openapi.yml\n  - openapi/crewai-cloud-case-studies-api-openapi.yml\n  - openapi/crewai-cloud-events-api-openapi.yml\n  - openapi/crewai-cloud-health-api-openapi.yml\n  - openapi/crewai-cloud-openapi.json\n  - openapi/crewai-cloud-webinars-api-openapi.yml\n- scope: content.events.read\n  description: Read events via GET /api/events\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/crewai-cloud-blog-posts-api-openapi.yml\n  - openapi/crewai-cloud-case-studies-api-openapi.yml\n  - openapi/crewai-cloud-events-api-openapi.yml\n  - openapi/crewai-cloud-health-api-openapi.yml\n  - openapi/crewai-cloud-openapi.json\n  - openapi/crewai-cloud-webinars-api-openapi.yml\n- scope: content.webinars.read\n  description: Read webinars via GET /api/webinars\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/crewai-cloud-blog-posts-api-openapi.yml\n  - openapi/crewai-cloud-case-studies-api-openapi.yml\n \
  \ - openapi/crewai-cloud-events-api-openapi.yml\n  - openapi/crewai-cloud-health-api-openapi.yml\n  - openapi/crewai-cloud-openapi.json\n  - openapi/crewai-cloud-webinars-api-openapi.yml\n- scope: email\n  description: Email address\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/crewai-cloud-blog-posts-api-openapi.yml\n  - openapi/crewai-cloud-case-studies-api-openapi.yml\n  - openapi/crewai-cloud-events-api-openapi.yml\n  - openapi/crewai-cloud-health-api-openapi.yml\n  - openapi/crewai-cloud-openapi.json\n  - openapi/crewai-cloud-webinars-api-openapi.yml\n- scope: mcp.tools.invoke\n  description: Invoke CrewAI MCP tools at POST /mcp\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/crewai-cloud-blog-posts-api-openapi.yml\n  - openapi/crewai-cloud-case-studies-api-openapi.yml\n  - openapi/crewai-cloud-events-api-openapi.yml\n  - openapi/crewai-cloud-health-api-openapi.yml\n  - openapi/crewai-cloud-openapi.json\n  - openapi/crewai-cloud-webinars-api-openapi.yml\n- scope:\
  \ openid\n  description: OpenID Connect identity\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/crewai-cloud-blog-posts-api-openapi.yml\n  - openapi/crewai-cloud-case-studies-api-openapi.yml\n  - openapi/crewai-cloud-events-api-openapi.yml\n  - openapi/crewai-cloud-health-api-openapi.yml\n  - openapi/crewai-cloud-openapi.json\n  - openapi/crewai-cloud-webinars-api-openapi.yml\n- scope: profile\n  description: User profile claims\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/crewai-cloud-blog-posts-api-openapi.yml\n  - openapi/crewai-cloud-case-studies-api-openapi.yml\n  - openapi/crewai-cloud-events-api-openapi.yml\n  - openapi/crewai-cloud-health-api-openapi.yml\n  - openapi/crewai-cloud-openapi.json\n  - openapi/crewai-cloud-webinars-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/crewai-cloud/scopes/crewai-cloud-scopes.yml
summary_line: 9 scopes · authorizationCode
tags:
- AI Agents
- AI Agent Platform
- Agent Orchestration
- Multi-Agent Systems
- Agent Management Platform
- Managed Agents
- Automation
- Observability
- Human-in-the-loop
- A2A
token_bound: false
token_urls:
- https://crewai.com/api/oauth/token
---
