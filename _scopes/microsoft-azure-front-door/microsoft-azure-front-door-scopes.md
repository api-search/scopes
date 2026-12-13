---
api_specs:
- filename: microsoft-azure-front-door-checkfrontdoornameavailability-api-openapi.yml
  format: yaml
  label: Azure Front Door Check Front Door Name Availability API
  slug: microsoft-azure-front-door-checkfrontdoornameavailability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-checkfrontdoornameavailability-api-openapi.yml
- filename: microsoft-azure-front-door-checkfrontdoornameavailabilitywithsubscription-api-openapi.yml
  format: yaml
  label: Azure Front Door Check Front Door Name Availability With Subscription API
  slug: microsoft-azure-front-door-checkfrontdoornameavailabilitywithsubscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-checkfrontdoornameavailabilitywithsubscription-api-openapi.yml
- filename: microsoft-azure-front-door-experiments-api-openapi.yml
  format: yaml
  label: Azure Front Door Experiments API
  slug: microsoft-azure-front-door-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-experiments-api-openapi.yml
- filename: microsoft-azure-front-door-frontdoors-api-openapi.yml
  format: yaml
  label: Azure Front Door Front Doors API
  slug: microsoft-azure-front-door-frontdoors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-frontdoors-api-openapi.yml
- filename: microsoft-azure-front-door-networkexperimentprofiles-api-openapi.yml
  format: yaml
  label: Azure Front Door Network Experiment Profiles API
  slug: microsoft-azure-front-door-networkexperimentprofiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-networkexperimentprofiles-api-openapi.yml
- filename: microsoft-azure-front-door-preconfiguredendpoints-api-openapi.yml
  format: yaml
  label: Azure Front Door Preconfigured Endpoints API
  slug: microsoft-azure-front-door-preconfiguredendpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-preconfiguredendpoints-api-openapi.yml
- filename: microsoft-azure-front-door-reports-api-openapi.yml
  format: yaml
  label: Azure Front Door Reports API
  slug: microsoft-azure-front-door-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-reports-api-openapi.yml
- filename: microsoft-azure-front-door-webapplicationfirewallmanagedrulesets-api-openapi.yml
  format: yaml
  label: Azure Front Door Web Application Firewall Managed Rule Sets API
  slug: microsoft-azure-front-door-webapplicationfirewallmanagedrulesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-webapplicationfirewallmanagedrulesets-api-openapi.yml
- filename: microsoft-azure-front-door-webapplicationfirewallpolicies-api-openapi.yml
  format: yaml
  label: Azure Front Door Web Application Firewall Policies API
  slug: microsoft-azure-front-door-webapplicationfirewallpolicies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-webapplicationfirewallpolicies-api-openapi.yml
- filename: microsoft-azure-front-door-operations-api-openapi.yml
  format: yaml
  label: Azure Front Door Operations API
  slug: microsoft-azure-front-door-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-operations-api-openapi.yml
- filename: microsoft-azure-front-door-profiles-api-openapi.yml
  format: yaml
  label: Azure Front Door Profiles API
  slug: microsoft-azure-front-door-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-azure-front-door/openapi/microsoft-azure-front-door-profiles-api-openapi.yml
authorization_urls:
- https://login.microsoftonline.com/common/oauth2/authorize
description: ''
docs: ''
flows:
- implicit
kind: oauth-scopes
layout: scope
method: derived
name: Azure Front Door Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Azure Front Door publishes 1 OAuth 2.0 scope via the implicit flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Azure Front Door API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Azure Front Door
provider_slug: microsoft-azure-front-door
schemes:
- description: Azure Active Directory OAuth2 Flow.
  flows:
  - authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize
    flow: implicit
  name: azure_auth
  source: openapi/microsoft-azure-front-door-openapi.yml
scope_count: 1
scope_names:
- user_impersonation
scopes:
- description: Impersonate your user account
  flows:
  - implicit
  scope: user_impersonation
slug: microsoft-azure-front-door-scopes
source_filename: microsoft-azure-front-door-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/microsoft-azure-front-door-openapi.yml\nschemes:\n- name: azure_auth\n  source: openapi/microsoft-azure-front-door-openapi.yml\n  flows:\n  - flow: implicit\n    authorizationUrl: https://login.microsoftonline.com/common/oauth2/authorize\n  description: Azure Active Directory OAuth2 Flow.\nscopes:\n- scope: user_impersonation\n  description: Impersonate your user account\n  flows:\n  - implicit\n  sources:\n  - openapi/microsoft-azure-front-door-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/microsoft-azure-front-door/scopes/microsoft-azure-front-door-scopes.yml
summary_line: 1 scope · implicit
tags:
- CDN
- Edge
- Global Routing
- Load Balancing
- WAF
token_bound: false
token_urls: []
---
