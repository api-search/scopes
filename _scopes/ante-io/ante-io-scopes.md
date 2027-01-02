---
authorization_urls: []
description: ''
docs: https://ante.io/guides/connect-your-ai
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Ante Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Ante publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ante API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ante
provider_slug: ante-io
schemes: []
scope_count: 1
scope_names:
- ante
scopes:
- description: The single OAuth scope advertised by the Ante authorization server and MCP protected-resource metadata. Effective access is narrowed at consent time (workspace, spaces, Read only vs Read and edit, and a separate publishing tick box) rather than by distinct scopes.
  flows: []
  scope: ante
slug: ante-io-scopes
source_filename: ante-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://auth.ante.io/.well-known/oauth-authorization-server/oauth\ndocs: https://ante.io/guides/connect-your-ai\nscopes:\n  - name: ante\n    description: The single OAuth scope advertised by the Ante authorization server and MCP protected-resource metadata. Effective access is narrowed at consent time (workspace, spaces, Read only vs Read and edit, and a separate publishing tick box) rather than by distinct scopes.\n    evidence:\n      - https://auth.ante.io/.well-known/oauth-authorization-server/oauth\n      - https://mcp.ante.io/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/ante-io/scopes/ante-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Knowledge Base
- Wiki
- Collaboration
- Documentation
- MCP
- Artificial Intelligence
- Confluence Alternative
token_bound: false
token_urls: []
---
