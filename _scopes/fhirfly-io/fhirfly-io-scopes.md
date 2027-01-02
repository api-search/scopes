---
api_specs:
- filename: fhirfly-io-claims-api-openapi.yml
  format: yaml
  label: FHIRfly Claims API
  slug: fhirfly-io-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-claims-api-openapi.yml
- filename: fhirfly-io-connectivity-api-openapi.yml
  format: yaml
  label: FHIRfly Connectivity API
  slug: fhirfly-io-connectivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-connectivity-api-openapi.yml
- filename: fhirfly-io-cvx-api-openapi.yml
  format: yaml
  label: FHIRfly CVX API
  slug: fhirfly-io-cvx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-cvx-api-openapi.yml
- filename: fhirfly-io-ddi-api-openapi.yml
  format: yaml
  label: FHIRfly DDI API
  slug: fhirfly-io-ddi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-ddi-api-openapi.yml
- filename: fhirfly-io-dm-d-api-openapi.yml
  format: yaml
  label: FHIRfly Dm+d API
  slug: fhirfly-io-dm-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-dm-d-api-openapi.yml
- filename: fhirfly-io-fda-labels-api-openapi.yml
  format: yaml
  label: FHIRfly FDA Labels API
  slug: fhirfly-io-fda-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-fda-labels-api-openapi.yml
- filename: fhirfly-io-hcc-api-openapi.yml
  format: yaml
  label: FHIRfly HCC API
  slug: fhirfly-io-hcc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-hcc-api-openapi.yml
- filename: fhirfly-io-icd-10-api-openapi.yml
  format: yaml
  label: FHIRfly ICD 10 API
  slug: fhirfly-io-icd-10-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-icd-10-api-openapi.yml
- filename: fhirfly-io-loinc-api-openapi.yml
  format: yaml
  label: FHIRfly LOINC API
  slug: fhirfly-io-loinc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-loinc-api-openapi.yml
- filename: fhirfly-io-mvx-api-openapi.yml
  format: yaml
  label: FHIRfly MVX API
  slug: fhirfly-io-mvx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-mvx-api-openapi.yml
- filename: fhirfly-io-ndc-api-openapi.yml
  format: yaml
  label: FHIRfly NDC API
  slug: fhirfly-io-ndc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-ndc-api-openapi.yml
- filename: fhirfly-io-npi-api-openapi.yml
  format: yaml
  label: FHIRfly NPI API
  slug: fhirfly-io-npi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-npi-api-openapi.yml
- filename: fhirfly-io-opcs-4-api-openapi.yml
  format: yaml
  label: FHIRfly OPCS 4 API
  slug: fhirfly-io-opcs-4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-opcs-4-api-openapi.yml
- filename: fhirfly-io-rxnorm-api-openapi.yml
  format: yaml
  label: FHIRfly Rx Norm API
  slug: fhirfly-io-rxnorm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-rxnorm-api-openapi.yml
- filename: fhirfly-io-search-api-openapi.yml
  format: yaml
  label: FHIRfly Search API
  slug: fhirfly-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-search-api-openapi.yml
- filename: fhirfly-io-sma-api-openapi.yml
  format: yaml
  label: FHIRfly SMA API
  slug: fhirfly-io-sma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-sma-api-openapi.yml
- filename: fhirfly-io-snomed-ct-api-openapi.yml
  format: yaml
  label: FHIRfly SNOMED CT API
  slug: fhirfly-io-snomed-ct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-snomed-ct-api-openapi.yml
authorization_urls: []
description: ''
docs: https://fhirfly.io/docs/getting-started/scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: FHIRfly Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only bearer + apiKey schemes; scopes come from the docs scopes page and the anonymous OAuth authorization-server metadata. Lookup endpoints need <system>.read, search endpoints need <system>.search; a missing scope returns 403 naming the required scope.
oauth_evidence: true
overview: 'FHIRfly publishes 57 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the FHIRfly API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FHIRfly
provider_slug: fhirfly-io
schemes: []
scope_count: 57
scope_names:
- ndc.read
- npi.read
- rxnorm.read
- loinc.read
- icd10.read
- cvx.read
- mvx.read
- fda-label.read
- snomed.read
- connectivity.read
- claims.read
- hcc.read
- opcs4.read
- dmd.read
- ucum.read
- rxclass.read
- hcpcs.read
- msdrg.read
- pos.read
- jcode.read
- ddi.read
- ndc.search
- npi.search
- rxnorm.search
- loinc.search
- icd10.search
- cvx.search
- mvx.search
- fda-label.search
- snomed.search
- hcc.search
- opcs4.search
- dmd.search
- ucum.search
- rxclass.search
- hcpcs.search
- msdrg.search
- mcp.ndc
- mcp.npi
- mcp.rxnorm
- mcp.loinc
- mcp.icd10
- mcp.cvx
- mcp.mvx
- mcp.fda-label
- mcp.snomed
- mcp.connectivity
- mcp.hcc
- mcp.opcs4
- mcp.dmd
- mcp.ucum
- mcp.rxclass
- mcp.hcpcs
- mcp.msdrg
- mcp.pos
- mcp.jcode
- mcp.ddi
scopes:
- description: Lookup and batch lookup access for ndc
  flows: []
  scope: ndc.read
- description: Lookup and batch lookup access for npi
  flows: []
  scope: npi.read
- description: Lookup and batch lookup access for rxnorm
  flows: []
  scope: rxnorm.read
- description: Lookup and batch lookup access for loinc
  flows: []
  scope: loinc.read
- description: Lookup and batch lookup access for icd10
  flows: []
  scope: icd10.read
- description: Lookup and batch lookup access for cvx
  flows: []
  scope: cvx.read
- description: Lookup and batch lookup access for mvx
  flows: []
  scope: mvx.read
- description: Lookup and batch lookup access for fda-label
  flows: []
  scope: fda-label.read
- description: Lookup and batch lookup access for snomed
  flows: []
  scope: snomed.read
- description: Lookup and batch lookup access for connectivity
  flows: []
  scope: connectivity.read
- description: Lookup and batch lookup access for claims
  flows: []
  scope: claims.read
- description: Lookup and batch lookup access for hcc
  flows: []
  scope: hcc.read
- description: Lookup and batch lookup access for opcs4
  flows: []
  scope: opcs4.read
- description: Lookup and batch lookup access for dmd
  flows: []
  scope: dmd.read
- description: Lookup and batch lookup access for ucum
  flows: []
  scope: ucum.read
- description: Lookup and batch lookup access for rxclass
  flows: []
  scope: rxclass.read
- description: Lookup and batch lookup access for hcpcs
  flows: []
  scope: hcpcs.read
- description: Lookup and batch lookup access for msdrg
  flows: []
  scope: msdrg.read
- description: Lookup and batch lookup access for pos
  flows: []
  scope: pos.read
- description: Lookup and batch lookup access for jcode
  flows: []
  scope: jcode.read
- description: Lookup and batch lookup access for ddi
  flows: []
  scope: ddi.read
- description: Full-text search access for ndc
  flows: []
  scope: ndc.search
- description: Full-text search access for npi
  flows: []
  scope: npi.search
- description: Full-text search access for rxnorm
  flows: []
  scope: rxnorm.search
- description: Full-text search access for loinc
  flows: []
  scope: loinc.search
- description: Full-text search access for icd10
  flows: []
  scope: icd10.search
- description: Full-text search access for cvx
  flows: []
  scope: cvx.search
- description: Full-text search access for mvx
  flows: []
  scope: mvx.search
- description: Full-text search access for fda-label
  flows: []
  scope: fda-label.search
- description: Full-text search access for snomed
  flows: []
  scope: snomed.search
- description: Full-text search access for hcc
  flows: []
  scope: hcc.search
- description: Full-text search access for opcs4
  flows: []
  scope: opcs4.search
- description: Full-text search access for dmd
  flows: []
  scope: dmd.search
- description: Full-text search access for ucum
  flows: []
  scope: ucum.search
- description: Full-text search access for rxclass
  flows: []
  scope: rxclass.search
- description: Full-text search access for hcpcs
  flows: []
  scope: hcpcs.search
- description: Full-text search access for msdrg
  flows: []
  scope: msdrg.search
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.ndc
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.npi
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.rxnorm
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.loinc
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.icd10
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.cvx
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.mvx
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.fda-label
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.snomed
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.connectivity
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.hcc
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.opcs4
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.dmd
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.ucum
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.rxclass
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.hcpcs
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.msdrg
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.pos
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.jcode
- description: MCP tool-family scope advertised in the authorization server metadata
  flows: []
  scope: mcp.ddi
slug: fhirfly-io-scopes
source_filename: fhirfly-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://fhirfly.io/docs/getting-started/scopes\ndocs: https://fhirfly.io/docs/getting-started/scopes\nnote: The OpenAPI declares only bearer + apiKey schemes; scopes come from the docs scopes page and the anonymous OAuth authorization-server metadata. Lookup endpoints need <system>.read, search endpoints need <system>.search; a missing scope returns 403 naming the required scope.\nscopes:\n- name: ndc.read\n  description: Lookup and batch lookup access for ndc\n  kind: read\n- name: npi.read\n  description: Lookup and batch lookup access for npi\n  kind: read\n- name: rxnorm.read\n  description: Lookup and batch lookup access for rxnorm\n  kind: read\n- name: loinc.read\n  description: Lookup and batch lookup access for loinc\n  kind: read\n- name: icd10.read\n  description: Lookup and batch lookup access for icd10\n  kind: read\n- name: cvx.read\n  description: Lookup and batch lookup access for cvx\n  kind: read\n- name:\
  \ mvx.read\n  description: Lookup and batch lookup access for mvx\n  kind: read\n- name: fda-label.read\n  description: Lookup and batch lookup access for fda-label\n  kind: read\n- name: snomed.read\n  description: Lookup and batch lookup access for snomed\n  kind: read\n- name: connectivity.read\n  description: Lookup and batch lookup access for connectivity\n  kind: read\n- name: claims.read\n  description: Lookup and batch lookup access for claims\n  kind: read\n- name: hcc.read\n  description: Lookup and batch lookup access for hcc\n  kind: read\n- name: opcs4.read\n  description: Lookup and batch lookup access for opcs4\n  kind: read\n- name: dmd.read\n  description: Lookup and batch lookup access for dmd\n  kind: read\n- name: ucum.read\n  description: Lookup and batch lookup access for ucum\n  kind: read\n- name: rxclass.read\n  description: Lookup and batch lookup access for rxclass\n  kind: read\n- name: hcpcs.read\n  description: Lookup and batch lookup access for hcpcs\n  kind:\
  \ read\n- name: msdrg.read\n  description: Lookup and batch lookup access for msdrg\n  kind: read\n- name: pos.read\n  description: Lookup and batch lookup access for pos\n  kind: read\n- name: jcode.read\n  description: Lookup and batch lookup access for jcode\n  kind: read\n- name: ddi.read\n  description: Lookup and batch lookup access for ddi\n  kind: read\n- name: ndc.search\n  description: Full-text search access for ndc\n  kind: search\n- name: npi.search\n  description: Full-text search access for npi\n  kind: search\n- name: rxnorm.search\n  description: Full-text search access for rxnorm\n  kind: search\n- name: loinc.search\n  description: Full-text search access for loinc\n  kind: search\n- name: icd10.search\n  description: Full-text search access for icd10\n  kind: search\n- name: cvx.search\n  description: Full-text search access for cvx\n  kind: search\n- name: mvx.search\n  description: Full-text search access for mvx\n  kind: search\n- name: fda-label.search\n  description:\
  \ Full-text search access for fda-label\n  kind: search\n- name: snomed.search\n  description: Full-text search access for snomed\n  kind: search\n- name: hcc.search\n  description: Full-text search access for hcc\n  kind: search\n- name: opcs4.search\n  description: Full-text search access for opcs4\n  kind: search\n- name: dmd.search\n  description: Full-text search access for dmd\n  kind: search\n- name: ucum.search\n  description: Full-text search access for ucum\n  kind: search\n- name: rxclass.search\n  description: Full-text search access for rxclass\n  kind: search\n- name: hcpcs.search\n  description: Full-text search access for hcpcs\n  kind: search\n- name: msdrg.search\n  description: Full-text search access for msdrg\n  kind: search\n- name: mcp.ndc\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.npi\n  description: MCP tool-family scope\
  \ advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.rxnorm\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.loinc\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.icd10\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.cvx\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.mvx\n  description: MCP tool-family scope advertised in the authorization server metadata\n\
  \  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.fda-label\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.snomed\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.connectivity\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.hcc\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.opcs4\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n\
  - name: mcp.dmd\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.ucum\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.rxclass\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.hcpcs\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.msdrg\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.pos\n  description: MCP tool-family\
  \ scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.jcode\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n- name: mcp.ddi\n  description: MCP tool-family scope advertised in the authorization server metadata\n  kind: mcp\n  source: https://api.fhirfly.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/fhirfly-io/scopes/fhirfly-io-scopes.yml
summary_line: 57 scopes
tags:
- Company
- Healthcare
- Clinical Terminology
- Drug Data
- Medical Coding
- FHIR
- MCP
- Reference Data
token_bound: false
token_urls: []
---
