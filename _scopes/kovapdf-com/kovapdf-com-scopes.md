---
api_specs:
- filename: kovapdf-com-account-api-openapi.yml
  format: yaml
  label: KovaPDF Account API
  slug: kovapdf-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-account-api-openapi.yml
- filename: kovapdf-com-files-and-jobs-api-openapi.yml
  format: yaml
  label: KovaPDF Files and jobs API
  slug: kovapdf-com-files-and-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-files-and-jobs-api-openapi.yml
- filename: kovapdf-com-signature-requests-api-openapi.yml
  format: yaml
  label: KovaPDF Signature requests API
  slug: kovapdf-com-signature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-signature-requests-api-openapi.yml
- filename: kovapdf-com-signatures-api-openapi.yml
  format: yaml
  label: KovaPDF Signatures API
  slug: kovapdf-com-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-signatures-api-openapi.yml
authorization_urls:
- https://api.kovapdf.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: KovaPDF Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'KovaPDF publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the KovaPDF API on a user''s behalf.


  Tokens are issued from https://api.kovapdf.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: KovaPDF
provider_slug: kovapdf-com
schemes:
- description: 'Connect with KovaPDF: an app asks the person to connect their account (authorization code with PKCE S256). The token acts as the person, with the same limits as their account on the website.'
  flows:
  - authorizationUrl: https://api.kovapdf.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.kovapdf.com/oauth/token
  name: connect
  source: openapi/kovapdf-com-openapi.json
scope_count: 4
scope_names:
- sign:read
- sign:write
- tools:run
- verify
scopes:
- description: List your signature requests and see who has signed.
  flows:
  - authorizationCode
  scope: sign:read
- description: Prepare signature requests and send them after you confirm.
  flows:
  - authorizationCode
  scope: sign:write
- description: Compress, merge, split, organize, convert, read text from scans, redact and convert Bangla or Hindi text, within your account's usual limits.
  flows:
  - authorizationCode
  scope: tools:run
- description: Check the digital signatures in a PDF and read the report.
  flows:
  - authorizationCode
  scope: verify
slug: kovapdf-com-scopes
source_filename: kovapdf-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/kovapdf-com-openapi.json\nschemes:\n- name: connect\n  source: openapi/kovapdf-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.kovapdf.com/oauth/authorize\n    tokenUrl: https://api.kovapdf.com/oauth/token\n  description: 'Connect with KovaPDF: an app asks the person to connect their account (authorization\n    code with PKCE S256). The token acts as the person, with the same limits as their account\n    on the website.'\nscopes:\n- scope: sign:read\n  description: List your signature requests and see who has signed.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/kovapdf-com-openapi.json\n- scope: sign:write\n  description: Prepare signature requests and send them after you confirm.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/kovapdf-com-openapi.json\n- scope: tools:run\n  description: Compress, merge, split, organize, convert, read text from scans,\
  \ redact and convert\n    Bangla or Hindi text, within your account's usual limits.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/kovapdf-com-openapi.json\n- scope: verify\n  description: Check the digital signatures in a PDF and read the report.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/kovapdf-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/kovapdf-com/scopes/kovapdf-com-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- PDF
- Tools
- Signature
- Documents
token_bound: false
token_urls:
- https://api.kovapdf.com/oauth/token
---
