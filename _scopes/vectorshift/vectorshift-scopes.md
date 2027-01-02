---
api_specs:
- filename: vectorshift-actions-api-openapi.yml
  format: yaml
  label: VectorShift Actions API
  slug: vectorshift-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-actions-api-openapi.yml
- filename: vectorshift-changes-api-openapi.yml
  format: yaml
  label: VectorShift Changes API
  slug: vectorshift-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-changes-api-openapi.yml
- filename: vectorshift-chatbot-api-openapi.yml
  format: yaml
  label: VectorShift Chatbot API
  slug: vectorshift-chatbot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-chatbot-api-openapi.yml
- filename: vectorshift-chatbots-api-openapi.yml
  format: yaml
  label: VectorShift Chatbots API
  slug: vectorshift-chatbots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-chatbots-api-openapi.yml
- filename: vectorshift-decisions-api-openapi.yml
  format: yaml
  label: VectorShift Decisions API
  slug: vectorshift-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-decisions-api-openapi.yml
- filename: vectorshift-facts-and-figures-api-openapi.yml
  format: yaml
  label: VectorShift facts and figures API
  slug: vectorshift-facts-and-figures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-facts-and-figures-api-openapi.yml
- filename: vectorshift-imports-api-openapi.yml
  format: yaml
  label: VectorShift Imports API
  slug: vectorshift-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-imports-api-openapi.yml
- filename: vectorshift-knowledge-base-api-openapi.yml
  format: yaml
  label: VectorShift Knowledge Base API
  slug: vectorshift-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-knowledge-base-api-openapi.yml
- filename: vectorshift-model-api-openapi.yml
  format: yaml
  label: VectorShift Model API
  slug: vectorshift-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-model-api-openapi.yml
- filename: vectorshift-pipeline-api-openapi.yml
  format: yaml
  label: VectorShift Pipeline API
  slug: vectorshift-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-pipeline-api-openapi.yml
- filename: vectorshift-pipelines-api-openapi.yml
  format: yaml
  label: VectorShift Pipelines API
  slug: vectorshift-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-pipelines-api-openapi.yml
- filename: vectorshift-record-search-api-openapi.yml
  format: yaml
  label: VectorShift Record Search API
  slug: vectorshift-record-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-record-search-api-openapi.yml
- filename: vectorshift-record-write-jobs-api-openapi.yml
  format: yaml
  label: VectorShift Record Write Jobs API
  slug: vectorshift-record-write-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-record-write-jobs-api-openapi.yml
- filename: vectorshift-records-api-openapi.yml
  format: yaml
  label: VectorShift Records API
  slug: vectorshift-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-records-api-openapi.yml
- filename: vectorshift-scenarios-api-openapi.yml
  format: yaml
  label: VectorShift Scenarios API
  slug: vectorshift-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-scenarios-api-openapi.yml
- filename: vectorshift-schema-api-openapi.yml
  format: yaml
  label: VectorShift Schema API
  slug: vectorshift-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-schema-api-openapi.yml
- filename: vectorshift-transformation-api-openapi.yml
  format: yaml
  label: VectorShift Transformation API
  slug: vectorshift-transformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-transformation-api-openapi.yml
- filename: vectorshift-transformations-api-openapi.yml
  format: yaml
  label: VectorShift Transformations API
  slug: vectorshift-transformations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-transformations-api-openapi.yml
- filename: vectorshift-users-api-openapi.yml
  format: yaml
  label: VectorShift Users API
  slug: vectorshift-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectorshift/openapi/vectorshift-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.vectorshift.ai/ontology/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: VectorShift Scopes
name_suffix: OAuth Scopes
note: Scopes are issued on API keys under Account -> API Keys -> Object model access. Keys without scopes keep access to the rest of the API but get 403 scope_required on ontology routes.
oauth_evidence: true
overview: 'VectorShift publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the VectorShift API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: VectorShift
provider_slug: vectorshift
schemes: []
scope_count: 9
scope_names:
- object_model:records:read
- object_model:records:write
- object_model:facts:read
- object_model:facts:write
- object_model:actions:run
- object_model:changes:read
- object_model:model:read
- object_model:model:configure
- users:read
scopes:
- description: List, query and search records, and read a record's related records, activity and evidence.
  flows: []
  scope: object_model:records:read
- description: Create, update and delete records, and run record write jobs.
  flows: []
  scope: object_model:records:write
- description: Read facts, and query and explain figures.
  flows: []
  scope: object_model:facts:read
- description: Record and withdraw facts, and create, rename and drop scenarios.
  flows: []
  scope: object_model:facts:write
- description: List and run the ontology's declared actions.
  flows: []
  scope: object_model:actions:run
- description: Read the change feed, for the streams the key's read scopes cover.
  flows: []
  scope: object_model:changes:read
- description: Read the ontology's definition, versions and diffs.
  flows: []
  scope: object_model:model:read
- description: Create the ontology, configure it, upgrade or revert it, and work with drafts.
  flows: []
  scope: object_model:model:configure
- description: Look up the organization's people by email or user id with GET /v1/users
  flows: []
  scope: users:read
slug: vectorshift-scopes
source_filename: vectorshift-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: VectorShift API key scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.vectorshift.ai/ontology/authentication\ndocs: https://docs.vectorshift.ai/ontology/authentication\nmechanism: scoped API keys (bearer), not OAuth\nscopes:\n- name: object_model:records:read\n  description: List, query and search records, and read a record's related records, activity and evidence.\n- name: object_model:records:write\n  description: Create, update and delete records, and run record write jobs.\n- name: object_model:facts:read\n  description: Read facts, and query and explain figures.\n- name: object_model:facts:write\n  description: Record and withdraw facts, and create, rename and drop scenarios.\n- name: object_model:actions:run\n  description: List and run the ontology's declared actions.\n- name: object_model:changes:read\n  description: Read the change feed, for the streams the key's read scopes cover.\n- name: object_model:model:read\n  description: Read the\
  \ ontology's definition, versions and diffs.\n- name: object_model:model:configure\n  description: Create the ontology, configure it, upgrade or revert it, and work with drafts.\n- name: users:read\n  description: Look up the organization's people by email or user id with GET /v1/users\npresets:\n- name: Read-only export\n  scopes:\n  - records:read\n  - facts:read\n  - changes:read\n- name: CRM sync\n  scopes:\n  - records:read\n  - records:write\n  - changes:read\n  - users:read\n- name: Full integration\n  scopes:\n  - every scope except model:configure, users:read included\nnote: Scopes are issued on API keys under Account -> API Keys -> Object model access. Keys without scopes keep access to the rest of the API but get 403 scope_required on ontology routes.\n"
source_yaml_url: https://artifacts.apis.io/vectorshift/scopes/vectorshift-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Generative AI
- No-Code
- Pipelines
- Knowledge Bases
- RAG
- Workflow Automation
- Chatbots
token_bound: false
token_urls: []
---
