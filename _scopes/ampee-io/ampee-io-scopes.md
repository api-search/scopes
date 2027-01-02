---
authorization_urls: []
description: ''
docs: https://ampee.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ampee Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ampee publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ampee API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ampee
provider_slug: ampee-io
schemes: []
scope_count: 2
scope_names:
- read
- control
scopes:
- description: Read charging status, charging history, savings and the solar forecast. The MCP page says reading uses ampee's latest readings, so it never wakes the car.
  flows: []
  scope: read
- description: Change how the car charges (pause, boost, charge to a level, set the solar charge limit). The MCP page says control only works if the user allows it when connecting and uses the same checks as the buttons in the app.
  flows: []
  scope: control
slug: ampee-io-scopes
source_filename: ampee-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://api.ampee.io/.well-known/oauth-protected-resource\n- https://ampee.io/mcp/\ndocs: https://ampee.io/mcp/\nscopes:\n- name: read\n  description: Read charging status, charging history, savings and the solar forecast. The MCP page says reading uses ampee's latest readings, so it never wakes the car.\n  applies_to: https://api.ampee.io/mcp\n- name: control\n  description: Change how the car charges (pause, boost, charge to a level, set the solar charge limit). The MCP page says control only works if the user allows it when connecting and uses the same checks as the buttons in the app.\n  applies_to: https://api.ampee.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/ampee-io/scopes/ampee-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Electric Vehicles
- EV Charging
- Solar
- Energy
- MCP
- Smart Home
token_bound: false
token_urls: []
---
