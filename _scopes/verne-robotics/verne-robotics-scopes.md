---
api_specs:
- filename: verne-robotics-openapi-generated.yml
  format: yaml
  label: Verne Finetune API
  slug: verne-finetune-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verne-robotics/openapi/_ae-authored/verne-robotics-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.vernerobotics.com/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Verne Robotics Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to organization API keys (not OAuth tokens); the docs name exactly these two.
oauth_evidence: true
overview: 'Verne Robotics publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Verne Robotics API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Verne Robotics
provider_slug: verne-robotics
schemes: []
scope_count: 2
scope_names:
- finetune:read
- finetune:write
scopes:
- description: List datasets and finetunes, read their status and download checkpoints.
  flows: []
  scope: finetune:read
- description: Also make datasets, upload files and start finetunes.
  flows: []
  scope: finetune:write
slug: verne-robotics-scopes
source_filename: verne-robotics-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.vernerobotics.com/api\ndocs: https://docs.vernerobotics.com/api\nname: Verne Robotics API key scopes\nnote: Scopes are attached to organization API keys (not OAuth tokens); the docs name exactly these two.\nscopes:\n- name: finetune:read\n  description: List datasets and finetunes, read their status and download checkpoints.\n  applies_to: Every GET route.\n- name: finetune:write\n  description: Also make datasets, upload files and start finetunes.\n  applies_to: Every POST route.\n"
source_yaml_url: https://artifacts.apis.io/verne-robotics/scopes/verne-robotics-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Robotics
- Physical AI
- Machine Learning
- Model Fine-Tuning
- Foundation Models
- Industrial Automation
token_bound: false
token_urls: []
---
