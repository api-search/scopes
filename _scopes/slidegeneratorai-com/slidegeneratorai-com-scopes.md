---
authorization_urls: []
description: ''
docs: https://slidegeneratorai.com/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: SlideGeneratorAI.com Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SlideGeneratorAI.com publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the SlideGeneratorAI.com API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SlideGeneratorAI.com
provider_slug: slidegeneratorai-com
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OIDC marker scope; present in authorization-server scopes_supported.
  flows: []
  scope: openid
- description: OIDC profile claims; present in authorization-server scopes_supported.
  flows: []
  scope: profile
- description: OIDC email claims; present in authorization-server scopes_supported.
  flows: []
  scope: email
- description: Refresh-token issuance for long-lived agent sessions; present in authorization-server scopes_supported.
  flows: []
  scope: offline_access
slug: slidegeneratorai-com-scopes
source_filename: slidegeneratorai-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://slidegeneratorai.com/.well-known/oauth-authorization-server\ndocs: https://slidegeneratorai.com/mcp-server\nname: SlideGeneratorAI.com OAuth scopes\nsummary: >-\n  SlideGeneratorAI.com advertises four scopes through its OAuth\n  authorization-server metadata document. The provider does not publish any\n  scopes reference page or fine-grained permission model; the MCP connector\n  docs say only that \"the token it receives is scoped to\n  https://slidegeneratorai.com/mcp, renews on its own and can be revoked\".\nscopes:\n  - name: openid\n    description: OIDC marker scope; present in authorization-server scopes_supported.\n  - name: profile\n    description: OIDC profile claims; present in authorization-server scopes_supported.\n  - name: email\n    description: OIDC email claims; present in authorization-server scopes_supported.\n  - name: offline_access\n    description: Refresh-token issuance for long-lived agent\
  \ sessions; present in authorization-server scopes_supported.\n"
source_yaml_url: https://artifacts.apis.io/slidegeneratorai-com/scopes/slidegeneratorai-com-scopes.yml
summary_line: 4 scopes
tags:
- Artificial Intelligence
- Presentations
- PowerPoint
- Slides
- PPTX
- Document Generation
- MCP
token_bound: false
token_urls: []
---
