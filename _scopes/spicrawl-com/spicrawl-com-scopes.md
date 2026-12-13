---
api_specs:
- filename: spicrawl-com-batch-api-openapi.yml
  format: yaml
  label: spicrawl-com Batch API
  slug: spicrawl-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-batch-api-openapi.yml
- filename: spicrawl-com-browser-api-openapi.yml
  format: yaml
  label: spicrawl-com Browser API
  slug: spicrawl-com-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-browser-api-openapi.yml
- filename: spicrawl-com-fleet-api-openapi.yml
  format: yaml
  label: spicrawl-com Fleet API
  slug: spicrawl-com-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-fleet-api-openapi.yml
- filename: spicrawl-com-health-api-openapi.yml
  format: yaml
  label: spicrawl-com Health API
  slug: spicrawl-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-health-api-openapi.yml
- filename: spicrawl-com-requests-api-openapi.yml
  format: yaml
  label: spicrawl-com Requests API
  slug: spicrawl-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-requests-api-openapi.yml
- filename: spicrawl-com-scrape-api-openapi.yml
  format: yaml
  label: spicrawl-com Scrape API
  slug: spicrawl-com-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-scrape-api-openapi.yml
- filename: spicrawl-com-sessions-api-openapi.yml
  format: yaml
  label: spicrawl-com Sessions API
  slug: spicrawl-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-sessions-api-openapi.yml
- filename: spicrawl-com-usage-api-openapi.yml
  format: yaml
  label: spicrawl-com Usage API
  slug: spicrawl-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-usage-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: derived
name: spicrawl-com Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'spicrawl-com publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the spicrawl-com API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: spicrawl-com
provider_slug: spicrawl-com
schemes: []
scope_count: 5
scope_names:
- scrape
- batch
- sessions
- browser
- read
scopes:
- description: Allows scraping requests. Granted by default.
  flows: []
  scope: scrape
- description: Allows batch scraping operations.
  flows: []
  scope: batch
- description: Allows managing sessions.
  flows: []
  scope: sessions
- description: Allows browser rendering capabilities.
  flows: []
  scope: browser
- description: Read-only access, granted deliberately.
  flows: []
  scope: read
slug: spicrawl-com-scopes
source_filename: spicrawl-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-10-31'\nmethod: derived\nsource: \"https://docs.spicrawl.com/openapi.yaml\"\nscopes:\n  - name: \"scrape\"\n    description: \"Allows scraping requests. Granted by default.\"\n  - name: \"batch\"\n    description: \"Allows batch scraping operations.\"\n  - name: \"sessions\"\n    description: \"Allows managing sessions.\"\n  - name: \"browser\"\n    description: \"Allows browser rendering capabilities.\"\n  - name: \"read\"\n    description: \"Read-only access, granted deliberately.\"\n"
source_yaml_url: https://artifacts.apis.io/spicrawl-com/scopes/spicrawl-com-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Web Scraping
- Data Extraction
- Automation
- Artificial Intelligence
token_bound: false
token_urls: []
---
