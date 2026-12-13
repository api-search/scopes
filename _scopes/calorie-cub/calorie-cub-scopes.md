---
authorization_urls: []
description: ''
docs: https://caloriecub.com/calorie-tracker-mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Calorie Cub Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Calorie Cub publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Calorie Cub API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Calorie Cub
provider_slug: calorie-cub
schemes: []
scope_count: 5
scope_names:
- diary:read
- diary:write
- library:write
- goals:write
- offline_access
scopes:
- description: Read tools (search, diary, summary, goals, weights, favorites, recipes) and send_feedback
  flows: []
  scope: diary:read
- description: log_meal, update_meal, delete_meal, copy_meals, log_weight (Pro)
  flows: []
  scope: diary:write
- description: save_food, save_recipe, set_favorite, suggest_food_correction (Pro)
  flows: []
  scope: library:write
- description: set_goals (Pro)
  flows: []
  scope: goals:write
- description: Requested at the token endpoint to receive a refresh token (auth.md)
  flows: []
  scope: offline_access
slug: calorie-cub-scopes
source_filename: calorie-cub-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Calorie Cub OAuth scopes\ngenerated: '2026-12-06'\nmethod: searched\nsource: https://caloriecub.com/auth.md\ndocs: https://caloriecub.com/calorie-tracker-mcp-server\nscopes:\n- name: diary:read\n  description: Read tools (search, diary, summary, goals, weights, favorites, recipes)\n    and send_feedback\n- name: diary:write\n  description: log_meal, update_meal, delete_meal, copy_meals, log_weight (Pro)\n- name: library:write\n  description: save_food, save_recipe, set_favorite, suggest_food_correction (Pro)\n- name: goals:write\n  description: set_goals (Pro)\n- name: offline_access\n  description: Requested at the token endpoint to receive a refresh token (auth.md)\n"
source_yaml_url: https://artifacts.apis.io/calorie-cub/scopes/calorie-cub-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Artificial Intelligence
- Nutrition
- Health
- MCP
token_bound: false
token_urls: []
---
