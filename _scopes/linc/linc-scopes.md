---
authorization_urls: []
description: ''
docs: https://docs.withlinc.com/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Linc AI Scopes
name_suffix: OAuth Scopes
note: Scopes documented on the MCP page and matching scopes_supported in https://dashboard.withlinc.com/.well-known/oauth-protected-resource. A token's client sees only the tools its scopes allow.
oauth_evidence: true
overview: 'Linc AI publishes 18 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Linc AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Linc AI
provider_slug: linc
schemes: []
scope_count: 18
scope_names:
- mcp:projects:read
- mcp:collections:read
- mcp:files:read
- mcp:sessions:read
- mcp:processes:read
- mcp:sop:read
- mcp:bpmn:read
- mcp:fitgap:read
- mcp:people:read
- mcp:plan:read
- mcp:miner:read
- mcp:roadmap:read
- mcp:oversight:read
- mcp:collections:write
- mcp:files:write
- mcp:sessions:write
- mcp:plan:write
- mcp:architect:write
scopes:
- description: Read initiatives (called projects in the API).
  flows: []
  scope: mcp:projects:read
- description: Read collections.
  flows: []
  scope: mcp:collections:read
- description: Read files and search documents / knowledge base.
  flows: []
  scope: mcp:files:read
- description: Read interview sessions; also unlocks interview names and verbatim quotes in other tools' evidence.
  flows: []
  scope: mcp:sessions:read
- description: Read process hierarchy
  flows: []
  scope: mcp:processes:read
- description: Read SOPs (Library process SOP
  flows: []
  scope: mcp:sop:read
- description: Read BPMN 2.0 diagrams.
  flows: []
  scope: mcp:bpmn:read
- description: Read Fit/Gap runs and results.
  flows: []
  scope: mcp:fitgap:read
- description: Read organization people and understanding.
  flows: []
  scope: mcp:people:read
- description: Read interview plans.
  flows: []
  scope: mcp:plan:read
- description: Read Miner imports (org admins where Miner is on).
  flows: []
  scope: mcp:miner:read
- description: Read implementation roadmaps.
  flows: []
  scope: mcp:roadmap:read
- description: Read governance policies
  flows: []
  scope: mcp:oversight:read
- description: Create collections.
  flows: []
  scope: mcp:collections:write
- description: Upload text documents.
  flows: []
  scope: mcp:files:write
- description: Create sessions and session assignments.
  flows: []
  scope: mcp:sessions:write
- description: Send interview plans.
  flows: []
  scope: mcp:plan:write
- description: Asking Architect questions (ask_architect, get_architect_answer), "which costs money per question".
  flows: []
  scope: mcp:architect:write
slug: linc-scopes
source_filename: linc-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-23''

  method: searched

  source: https://docs.withlinc.com/mcp

  docs: https://docs.withlinc.com/mcp

  note: Scopes documented on the MCP page and matching scopes_supported in https://dashboard.withlinc.com/.well-known/oauth-protected-resource. A token''s client sees only the tools its scopes allow.

  scopes:

  - {name: ''mcp:projects:read'', access: read, description: Read initiatives (called projects in the API).}

  - {name: ''mcp:collections:read'', access: read, description: Read collections.}

  - {name: ''mcp:files:read'', access: read, description: Read files and search documents / knowledge base.}

  - {name: ''mcp:sessions:read'', access: read, description: Read interview sessions; also unlocks interview names and verbatim quotes in other tools'' evidence.}

  - {name: ''mcp:processes:read'', access: read, description: Read process hierarchy, gaps, workforce/baseline tools, open questions, library processes, automation spec schema.}

  - {name: ''mcp:sop:read'', access: read, description: Read SOPs (Library process SOP, automation spec).}

  - {name: ''mcp:bpmn:read'', access: read, description: Read BPMN 2.0 diagrams.}

  - {name: ''mcp:fitgap:read'', access: read, description: Read Fit/Gap runs and results.}

  - {name: ''mcp:people:read'', access: read, description: Read organization people and understanding.}

  - {name: ''mcp:plan:read'', access: read, description: Read interview plans.}

  - {name: ''mcp:miner:read'', access: read, description: Read Miner imports (org admins where Miner is on).}

  - {name: ''mcp:roadmap:read'', access: read, description: Read implementation roadmaps.}

  - {name: ''mcp:oversight:read'', access: read, description: Read governance policies, review queue, dashboard and recording days.}

  - {name: ''mcp:collections:write'', access: write, description: Create collections.}

  - {name: ''mcp:files:write'', access: write, description: Upload text documents.}

  - {name: ''mcp:sessions:write'', access: write, description: Create sessions and session assignments.}

  - {name: ''mcp:plan:write'', access: write, description: Send interview plans.}

  - {name: ''mcp:architect:write'', access: write, description: ''Asking Architect questions (ask_architect, get_architect_answer), "which costs money per question".''}

  '
source_yaml_url: https://artifacts.apis.io/linc/scopes/linc-scopes.yml
summary_line: 18 scopes
tags:
- Company
- Process Intelligence
- Artificial Intelligence
- AI Agents
- Process Mining
- Enterprise AI
- Workflow Automation
token_bound: false
token_urls: []
---
