---
api_specs:
- filename: grdf-catalog-api-openapi.yml
  format: yaml
  label: GRDF Catalog API
  slug: grdf-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-catalog-api-openapi.yml
- filename: grdf-dataset-api-openapi.yml
  format: yaml
  label: GRDF Dataset API
  slug: grdf-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-dataset-api-openapi.yml
- filename: grdf-donn-es-contractuelles-api-openapi.yml
  format: yaml
  label: GRDF Données contractuelles API
  slug: grdf-donn-es-contractuelles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-contractuelles-api-openapi.yml
- filename: grdf-donn-es-d-injection-api-openapi.yml
  format: yaml
  label: GRDF Données d'injection API
  slug: grdf-donn-es-d-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-d-injection-api-openapi.yml
- filename: grdf-donn-es-de-consommation-api-openapi.yml
  format: yaml
  label: GRDF Données de consommation API
  slug: grdf-donn-es-de-consommation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-de-consommation-api-openapi.yml
- filename: grdf-donn-es-techniques-api-openapi.yml
  format: yaml
  label: GRDF Données techniques API
  slug: grdf-donn-es-techniques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-techniques-api-openapi.yml
- filename: grdf-droits-d-acc-s-api-openapi.yml
  format: yaml
  label: GRDF Droits d'accès API
  slug: grdf-droits-d-acc-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-droits-d-acc-s-api-openapi.yml
authorization_urls: []
description: ''
docs: https://sites.grdf.fr/web/portail-api-grdf-adict/documentation-api-grdf-adict-production
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: GRDF Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'GRDF publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the GRDF API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GRDF
provider_slug: grdf
schemes: []
scope_count: 2
scope_names:
- /adict/v2
- /adict/bas/v6
scopes:
- description: Access to API GRDF ADICT production (client_credentials token from adict-connexion.grdf.fr), per the provider Postman collection.
  flows: []
  scope: /adict/v2
- description: Access to the GRDF ADICT sandbox (Bac à Sable), per the provider sandbox Postman collection.
  flows: []
  scope: /adict/bas/v6
slug: grdf-scopes
source_filename: grdf-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: GRDF OAuth scopes\ngenerated: '2026-11-24'\nmethod: searched\nsource: postman/grdf-adict-b2b-prod-v1.9.postman_collection.json\ndocs: https://sites.grdf.fr/web/portail-api-grdf-adict/documentation-api-grdf-adict-production\nscopes:\n- name: /adict/v2\n  description: Access to API GRDF ADICT production (client_credentials token from adict-connexion.grdf.fr), per the provider Postman collection.\n- name: /adict/bas/v6\n  description: Access to the GRDF ADICT sandbox (Bac à Sable), per the provider sandbox Postman collection.\n"
source_yaml_url: https://artifacts.apis.io/grdf/scopes/grdf-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Energy
- Natural Gas
- Utilities
- Smart Metering
- Open Data
- Consumption Data
- France
token_bound: false
token_urls: []
---
