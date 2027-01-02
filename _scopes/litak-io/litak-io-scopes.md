---
authorization_urls: []
description: ''
docs: https://litak.io/mcp-guide
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Litak Scopes
name_suffix: OAuth Scopes
note: scopes_supported is identical in the protected-resource and authorization-server metadata. Tool mapping from the provider's Capabilities table. Writes require the matching read permission.
oauth_evidence: true
overview: 'Litak publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Litak API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Litak
provider_slug: litak-io
schemes: []
scope_count: 8
scope_names:
- goals:read
- habits:read
- wheel:read
- planner:read
- habits:write
- planner:write
- sleep:read
- sleep:write
scopes:
- description: Read life, year, quarter or week goals
  flows: []
  scope: goals:read
- description: Read habits, check-ins and planned dates
  flows: []
  scope: habits:read
- description: Read the latest saved Wheel of Life scores
  flows: []
  scope: wheel:read
- description: Read the week plan and main daily task
  flows: []
  scope: planner:read
- description: Record completion on a planned day or undo a check
  flows: []
  scope: habits:write
- description: Create tasks, set the main daily task and record task completion
  flows: []
  scope: planner:write
- description: Read recorded sleep hours
  flows: []
  scope: sleep:read
- description: Record explicitly reported whole sleep hours, 0-24
  flows: []
  scope: sleep:write
slug: litak-io-scopes
source_filename: litak-io-scopes.yml
source_heading: OAuth Scopes
source_url: https://litak.io/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://litak.io/.well-known/oauth-protected-resource/mcp\nsources:\n- https://litak.io/.well-known/oauth-authorization-server\n- https://github.com/Givi-hub/litak-mcp/blob/codex/mcp-listing/README.md\ndocs: https://litak.io/mcp-guide\nname: Litak MCP OAuth scopes\nnote: scopes_supported is identical in the protected-resource and authorization-server metadata. Tool mapping from the provider's Capabilities table. Writes require the matching read permission.\nscopes:\n- name: goals:read\n  description: Read life, year, quarter or week goals\n  tools: [get_goals]\n- name: habits:read\n  description: Read habits, check-ins and planned dates\n  tools: [get_habits]\n- name: wheel:read\n  description: Read the latest saved Wheel of Life scores\n  tools: [get_wheel_result]\n- name: planner:read\n  description: Read the week plan and main daily task\n  tools: [get_week_plan]\n- name: habits:write\n  description: Record completion on a\
  \ planned day or undo a check\n  tools: [set_habit_completion]\n- name: planner:write\n  description: Create tasks, set the main daily task and record task completion\n  tools: [create_task, set_task_of_day, set_task_completion]\n- name: sleep:read\n  description: Read recorded sleep hours\n  tools: [get_sleep]\n- name: sleep:write\n  description: Record explicitly reported whole sleep hours, 0-24\n  tools: [set_sleep_entry]\ndefault_challenge_scope: goals:read habits:read wheel:read planner:read\n"
source_yaml_url: https://artifacts.apis.io/litak-io/scopes/litak-io-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Productivity
- Habit Tracking
- Goal-Setting
- Personal Planning
- Wellness
- AI Coaching
- MCP
token_bound: false
token_urls: []
---
