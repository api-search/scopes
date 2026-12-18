---
api_specs:
- filename: haplotype-labs-billing-api-openapi.yml
  format: yaml
  label: Haplotype Labs Billing API
  slug: haplotype-labs-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-billing-api-openapi.yml
- filename: haplotype-labs-biobank-api-openapi.yml
  format: yaml
  label: Haplotype Labs Biobank API
  slug: haplotype-labs-biobank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-biobank-api-openapi.yml
- filename: haplotype-labs-chat-api-openapi.yml
  format: yaml
  label: Haplotype Labs Chat API
  slug: haplotype-labs-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-chat-api-openapi.yml
- filename: haplotype-labs-connect-api-openapi.yml
  format: yaml
  label: Haplotype Labs Connect API
  slug: haplotype-labs-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-connect-api-openapi.yml
- filename: haplotype-labs-feature-api-openapi.yml
  format: yaml
  label: Haplotype Labs Feature API
  slug: haplotype-labs-feature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-feature-api-openapi.yml
- filename: haplotype-labs-file-api-openapi.yml
  format: yaml
  label: Haplotype Labs File API
  slug: haplotype-labs-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-file-api-openapi.yml
- filename: haplotype-labs-member-api-openapi.yml
  format: yaml
  label: Haplotype Labs Member API
  slug: haplotype-labs-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-member-api-openapi.yml
- filename: haplotype-labs-meta-api-openapi.yml
  format: yaml
  label: Haplotype Labs Meta API
  slug: haplotype-labs-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-meta-api-openapi.yml
- filename: haplotype-labs-pgs-api-openapi.yml
  format: yaml
  label: Haplotype Labs Pgs API
  slug: haplotype-labs-pgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-pgs-api-openapi.yml
- filename: haplotype-labs-report-api-openapi.yml
  format: yaml
  label: Haplotype Labs Report API
  slug: haplotype-labs-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-report-api-openapi.yml
- filename: haplotype-labs-sample-api-openapi.yml
  format: yaml
  label: Haplotype Labs Sample API
  slug: haplotype-labs-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-sample-api-openapi.yml
- filename: haplotype-labs-support-api-openapi.yml
  format: yaml
  label: Haplotype Labs Support API
  slug: haplotype-labs-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-support-api-openapi.yml
- filename: haplotype-labs-upload-api-openapi.yml
  format: yaml
  label: Haplotype Labs Upload API
  slug: haplotype-labs-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-upload-api-openapi.yml
- filename: haplotype-labs-user-api-openapi.yml
  format: yaml
  label: Haplotype Labs User API
  slug: haplotype-labs-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-user-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.haplotype.ai/developers/connect-wallet/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Haplotype Labs Scopes
name_suffix: OAuth Scopes
note: Scopes apply to the MCP server at https://api.haplotype.ai/mcp. The docs say the table "is generated from the server's own scope list". A tool the token has no scope for is left out of tools/list and fails with missing_scope. Apps can ask only for scopes Haplotype approved; browser (connect.js) apps get only samples:read and variants:read.
oauth_evidence: true
overview: 'Haplotype Labs publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Haplotype Labs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Haplotype Labs
provider_slug: haplotype-labs
schemes: []
scope_count: 7
scope_names:
- samples:read
- variants:read
- scores:read
- runs:write
- openid
- offline_access
- email
scopes:
- description: See which genotype files you have and how they were processed
  flows: []
  scope: samples:read
- description: Read your genotype at the positions it asks about
  flows: []
  scope: variants:read
- description: Read your polygenic scores and analysis runs
  flows: []
  scope: scores:read
- description: Start new analyses on your genotypes and send questions to biobanks
  flows: []
  scope: runs:write
- description: Required alongside the wallet scopes (OpenID Connect).
  flows: []
  scope: openid
- description: Returns a refresh token; without it the user must re-authorize every 15 minutes.
  flows: []
  scope: offline_access
- description: Adds the user's email address to the ID token.
  flows: []
  scope: email
slug: haplotype-labs-scopes
source_filename: haplotype-labs-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.haplotype.ai/developers/connect-wallet/\ndocs: https://www.haplotype.ai/developers/connect-wallet/\nmachine_readable: json-schema/haplotype-labs-wallet-connect-contract.json\nnote: Scopes apply to the MCP server at https://api.haplotype.ai/mcp. The docs say the table \"is generated from\n  the server's own scope list\". A tool the token has no scope for is left out of tools/list and fails with\n  missing_scope. Apps can ask only for scopes Haplotype approved; browser (connect.js) apps get only samples:read\n  and variants:read.\nscopes:\n- name: samples:read\n  title: View genotype files\n  description: See which genotype files you have and how they were processed\n  tools: [get_sample, list_samples]\n- name: variants:read\n  title: Read genotypes\n  description: Read your genotype at the positions it asks about\n  tools: [get_genotypes, get_report, query_variants]\n- name: scores:read\n  title: Read scores and\
  \ runs\n  description: Read your polygenic scores and analysis runs\n  tools: [get_biobank_request, get_run, list_biobank_requests, list_member_pgs_scores, list_runs]\n- name: runs:write\n  title: Start analyses\n  description: Start new analyses on your genotypes and send questions to biobanks\n  tools: [schedule_run, submit_biobank_request]\n- name: openid\n  description: Required alongside the wallet scopes (OpenID Connect).\n- name: offline_access\n  description: Returns a refresh token; without it the user must re-authorize every 15 minutes.\n- name: email\n  description: Adds the user's email address to the ID token.\nunscoped_tools:\n  note: Read public reference data and work with any valid token.\n  tools: [get_algorithm, list_algorithms, list_brava_associations, list_brava_traits, list_gwas_associations,\n    list_pgs_categories, list_reports, lookup_clingen, lookup_cpic, lookup_variant_references, report_issue]\n"
source_yaml_url: https://artifacts.apis.io/haplotype-labs/scopes/haplotype-labs-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Genetics
- Genomics
- Population Genetics
- Polygenic Risk Scores
- Healthcare
- Bioinformatics
- Y Combinator
token_bound: false
token_urls: []
---
