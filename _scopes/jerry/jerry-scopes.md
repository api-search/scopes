---
authorization_urls: []
description: ''
docs: https://mcp.jerry.ai/docs#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Jerry Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Jerry publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Jerry API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Jerry
provider_slug: jerry
schemes: []
scope_count: 8
scope_names:
- https://api.jerry.ai/app/account.profile:read
- https://api.jerry.ai/app/insurance.profile:write
- https://api.jerry.ai/app/quotes.final_prices:write
- https://api.jerry.ai/app/quotes:read
- https://api.jerry.ai/app/quotes:write
- https://api.jerry.ai/app/shopping.intents:read
- https://api.jerry.ai/app/shopping.intents:write
- offline_access
scopes:
- description: Read the contact details on the customer's Jerry account.
  flows: []
  scope: https://api.jerry.ai/app/account.profile:read
- description: Update the customer's insurance application and create their profile.
  flows: []
  scope: https://api.jerry.ai/app/insurance.profile:write
- description: Request a confirmed rate from an insurer.
  flows: []
  scope: https://api.jerry.ai/app/quotes.final_prices:write
- description: Read the customer's quotes and quote progress.
  flows: []
  scope: https://api.jerry.ai/app/quotes:read
- description: Request insurance quotes from insurers.
  flows: []
  scope: https://api.jerry.ai/app/quotes:write
- description: Read the customer's shopping rounds, plans and applications.
  flows: []
  scope: https://api.jerry.ai/app/shopping.intents:read
- description: Create and update shopping rounds and confirm application reviews.
  flows: []
  scope: https://api.jerry.ai/app/shopping.intents:write
- description: Ask for offline_access to get a refresh token.
  flows: []
  scope: offline_access
slug: jerry-scopes
source_filename: jerry-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: searched\nsource: https://mcp.jerry.ai/docs\ndocs: https://mcp.jerry.ai/docs#scopes\nname: Jerry MCP OAuth scopes\nprefix: https://api.jerry.ai/app/\nscopes:\n- name: https://api.jerry.ai/app/account.profile:read\n  description: Read the contact details on the customer's Jerry account.\n  tools:\n  - jerry_get_account\n- name: https://api.jerry.ai/app/insurance.profile:write\n  description: Update the customer's insurance application and create their profile.\n  tools:\n  - jerry_update_application\n- name: https://api.jerry.ai/app/quotes.final_prices:write\n  description: Request a confirmed rate from an insurer.\n  tools:\n  - jerry_request_final_price\n  - jerry_request_checkout\n  - jerry_answer_purchase_questions\n- name: https://api.jerry.ai/app/quotes:read\n  description: Read the customer's quotes and quote progress.\n  tools:\n  - jerry_get_quotes\n- name: https://api.jerry.ai/app/quotes:write\n  description: Request insurance quotes\
  \ from insurers.\n  tools:\n  - jerry_request_quotes\n- name: https://api.jerry.ai/app/shopping.intents:read\n  description: Read the customer's shopping rounds, plans and applications.\n  tools:\n  - jerry_wait\n  - jerry_get_status\n- name: https://api.jerry.ai/app/shopping.intents:write\n  description: Create and update shopping rounds and confirm application reviews.\n  tools:\n  - jerry_start_shopping\n- name: offline_access\n  description: Ask for offline_access to get a refresh token.\n"
source_yaml_url: https://artifacts.apis.io/jerry/scopes/jerry-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Insurance
- Insurtech
- Auto Insurance
- Insurance Broker
- Automotive
- Consumer Finance
- MCP
- Telematics
- Mobile App
- Artificial Intelligence
token_bound: false
token_urls: []
---
