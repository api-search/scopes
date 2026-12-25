---
api_specs:
- filename: formul-io-calculators-api-openapi.yml
  format: yaml
  label: Formul.io Calculators API
  slug: formul-io-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-calculators-api-openapi.yml
- filename: formul-io-ingredients-api-openapi.yml
  format: yaml
  label: Formul.io Ingredients API
  slug: formul-io-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-ingredients-api-openapi.yml
- filename: formul-io-public-api-openapi.yml
  format: yaml
  label: Formul.io Public API
  slug: formul-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-public-api-openapi.yml
- filename: formul-io-recipes-api-openapi.yml
  format: yaml
  label: Formul.io Recipes API
  slug: formul-io-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-recipes-api-openapi.yml
authorization_urls: []
description: ''
docs: https://formul.io/mcp/guide
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Formul.io Scopes
name_suffix: OAuth Scopes
note: Scopes apply to OAuth 2.1 tokens and API keys (per-key permissions). inventory:read and inventory:write appear only on accounts with Inventory enabled; shopping:read only on accounts with Shopping enabled. A subscription restriction is separate from OAuth permissions. The OpenAPI does not declare oauth2 scopes; these come from the docs and the server card.
oauth_evidence: true
overview: 'Formul.io publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Formul.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Formul.io
provider_slug: formul-io
schemes: []
scope_count: 9
scope_names:
- recipes:read
- recipes:write
- ingredients:read
- ingredients:write
- calculate
- diagnose
- inventory:read
- inventory:write
- shopping:read
scopes:
- description: List and read recipes, collections, notes and process graphs.
  flows: []
  scope: recipes:read
- description: Create, edit and delete recipes, notes and collections; author process graphs.
  flows: []
  scope: recipes:write
- description: Search the ingredient library and find substitutes.
  flows: []
  scope: ingredients:read
- description: Create and edit your custom ingredients.
  flows: []
  scope: ingredients:write
- description: Run metrics and simulations, read calculator guides.
  flows: []
  scope: calculate
- description: Analyse recipes — quality score, issues and fixes.
  flows: []
  scope: diagnose
- description: 'Read your stock: low and expiring batches, and stock checks for recipes.'
  flows: []
  scope: inventory:read
- description: Add lots you bought or received to your stock.
  flows: []
  scope: inventory:write
- description: Read your shopping lists.
  flows: []
  scope: shopping:read
slug: formul-io-scopes
source_filename: formul-io-scopes.yml
source_heading: OAuth Scopes
source_url: https://formul.io/mcp/guide
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://formul.io/mcp/guide\ndocs: https://formul.io/mcp/guide\nscheme: OAuth2\nnote: Scopes apply to OAuth 2.1 tokens and API keys (per-key permissions). inventory:read and inventory:write appear only on accounts with Inventory enabled; shopping:read only on accounts with Shopping enabled. A subscription restriction is separate from OAuth permissions. The OpenAPI does not declare oauth2 scopes; these come from the docs and the server card.\nscopes:\n- name: recipes:read\n  description: List and read recipes, collections, notes and process graphs.\n- name: recipes:write\n  description: Create, edit and delete recipes, notes and collections; author process graphs.\n- name: ingredients:read\n  description: Search the ingredient library and find substitutes.\n- name: ingredients:write\n  description: Create and edit your custom ingredients.\n- name: calculate\n  description: Run metrics and simulations, read calculator guides.\n\
  - name: diagnose\n  description: Analyse recipes — quality score, issues and fixes.\n- name: inventory:read\n  description: 'Read your stock: low and expiring batches, and stock checks for recipes.'\n- name: inventory:write\n  description: Add lots you bought or received to your stock.\n- name: shopping:read\n  description: Read your shopping lists.\nsources:\n- https://formul.io/mcp/guide\n- https://formul.io/.well-known/mcp/server-card.json\n"
source_yaml_url: https://artifacts.apis.io/formul-io/scopes/formul-io-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Confectionery
- Food Science
- Recipe Formulation
- Water Activity
- Shelf Life
- MCP
- Food and Beverage
token_bound: false
token_urls: []
---
