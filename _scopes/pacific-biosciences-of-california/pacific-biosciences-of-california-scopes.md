---
api_specs:
- filename: pacific-biosciences-of-california-smrt-link-api-openapi.yml
  format: yaml
  label: Pacific Biosciences of California Smrt Link API
  slug: pacific-biosciences-of-california-smrt-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacific-biosciences-of-california/openapi/pacific-biosciences-of-california-smrt-link-api-openapi.yml
- filename: pacific-biosciences-of-california-status-api-openapi.yml
  format: yaml
  label: Pacific Biosciences of California Status API
  slug: pacific-biosciences-of-california-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pacific-biosciences-of-california/openapi/pacific-biosciences-of-california-status-api-openapi.yml
authorization_urls: []
description: ''
docs: https://smrtlink.how/latest/administer/api/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Pacific Biosciences of California Scopes
name_suffix: OAuth Scopes
note: Roles (PbAdmin, PbLabTech, PbBioinformatician, PbInstrument) come from the contract x-pb-scopes extension; the token request in the API guide passes space-separated scopes.
oauth_evidence: true
overview: 'Pacific Biosciences of California publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pacific Biosciences of California API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pacific Biosciences of California
provider_slug: pacific-biosciences-of-california
schemes: []
scope_count: 12
scope_names:
- instruments
- runs
- sample-setup
- data-management
- analysis
- smrtlink-admin
- pb-instrument
- welcome
- run-design
- run-qc
- openid
- userinfo
scopes:
- description: Instrument Control Authorization
  flows: []
  scope: instruments
- description: Runs Authorization
  flows: []
  scope: runs
- description: Sample Setup Authorization
  flows: []
  scope: sample-setup
- description: Data Management Authorization
  flows: []
  scope: data-management
- description: SMRT Analysis Authorization
  flows: []
  scope: analysis
- description: Admin Authorization
  flows: []
  scope: smrtlink-admin
- description: Instrument Admin Authorization
  flows: []
  scope: pb-instrument
- description: Named in the SMRT Link API guide token request scope list
  flows: []
  scope: welcome
- description: Named in the SMRT Link API guide token request scope list
  flows: []
  scope: run-design
- description: Named in the SMRT Link API guide token request scope list
  flows: []
  scope: run-qc
- description: Named in the SMRT Link API guide token request scope list
  flows: []
  scope: openid
- description: Named in the SMRT Link API guide token request scope list
  flows: []
  scope: userinfo
slug: pacific-biosciences-of-california-scopes
source_filename: pacific-biosciences-of-california-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Pacific Biosciences of California OAuth scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://smrtlink.pacbcloud.com/docs/services/smrtlink_swagger.json (x-pb-scopes)\ndocs: https://smrtlink.how/latest/administer/api/\nscopes:\n- scope: instruments\n  description: Instrument Control Authorization\n  roles:\n  - PbAdmin\n  - PbLabTech\n  - PbInstrument\n- scope: runs\n  description: Runs Authorization\n  roles:\n  - PbAdmin\n  - PbLabTech\n  - PbBioinformatician\n  - PbInstrument\n- scope: sample-setup\n  description: Sample Setup Authorization\n  roles:\n  - PbAdmin\n  - PbLabTech\n- scope: data-management\n  description: Data Management Authorization\n  roles:\n  - PbAdmin\n  - PbLabTech\n  - PbBioinformatician\n  - PbInstrument\n- scope: analysis\n  description: SMRT Analysis Authorization\n  roles:\n  - PbAdmin\n  - PbLabTech\n  - PbBioinformatician\n  - PbInstrument\n- scope: smrtlink-admin\n  description: Admin Authorization\n  roles:\n  - PbAdmin\n\
  - scope: pb-instrument\n  description: Instrument Admin Authorization\n  roles:\n  - PbAdmin\n  - PbInstrument\n- scope: welcome\n  description: Named in the SMRT Link API guide token request scope list\n  roles: null\n- scope: run-design\n  description: Named in the SMRT Link API guide token request scope list\n  roles: null\n- scope: run-qc\n  description: Named in the SMRT Link API guide token request scope list\n  roles: null\n- scope: openid\n  description: Named in the SMRT Link API guide token request scope list\n  roles: null\n- scope: userinfo\n  description: Named in the SMRT Link API guide token request scope list\n  roles: null\nnote: Roles (PbAdmin, PbLabTech, PbBioinformatician, PbInstrument) come from the contract x-pb-scopes extension; the token request in the API guide passes space-separated scopes.\n"
source_yaml_url: https://artifacts.apis.io/pacific-biosciences-of-california/scopes/pacific-biosciences-of-california-scopes.yml
summary_line: 12 scopes
tags:
- Company
- Genomics
- DNA Sequencing
- Bioinformatics
- Life Sciences
- Laboratory Automation
- Research Tools
token_bound: false
token_urls: []
---
