---
api_specs:
- filename: fitko-routing-api-openapi.yml
  format: yaml
  label: FIT-Connect Routing API
  slug: fit-connect-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-routing-api-openapi.yml
- filename: fitko-antwort-empfangen-api-openapi.yml
  format: yaml
  label: FITKO Antwort empfangen API
  slug: fitko-antwort-empfangen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-antwort-empfangen-api-openapi.yml
- filename: fitko-antwort-senden-api-openapi.yml
  format: yaml
  label: FITKO Antwort senden API
  slug: fitko-antwort-senden-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-antwort-senden-api-openapi.yml
- filename: fitko-area-api-openapi.yml
  format: yaml
  label: FITKO Area API
  slug: fitko-area-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-area-api-openapi.yml
- filename: fitko-einreichungs-bermittlung-api-openapi.yml
  format: yaml
  label: FITKO Einreichungsübermittlung API
  slug: fitko-einreichungs-bermittlung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-einreichungs-bermittlung-api-openapi.yml
- filename: fitko-einreichungsempfang-api-openapi.yml
  format: yaml
  label: FITKO Einreichungsempfang API
  slug: fitko-einreichungsempfang-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-einreichungsempfang-api-openapi.yml
- filename: fitko-fachlich-api-openapi.yml
  format: yaml
  label: FITKO Fachlich API
  slug: fitko-fachlich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-fachlich-api-openapi.yml
- filename: fitko-search-api-openapi.yml
  format: yaml
  label: FITKO Search API
  slug: fitko-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-search-api-openapi.yml
- filename: fitko-technisch-api-openapi.yml
  format: yaml
  label: FITKO Technisch API
  slug: fitko-technisch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-technisch-api-openapi.yml
- filename: fitko-vorgangsverwaltung-api-openapi.yml
  format: yaml
  label: FITKO Vorgangsverwaltung API
  slug: fitko-vorgangsverwaltung-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-vorgangsverwaltung-api-openapi.yml
- filename: fitko-webhooks-api-openapi.yml
  format: yaml
  label: FITKO Webhooks API
  slug: fitko-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitko/openapi/fitko-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: FITKO Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'FITKO publishes 4 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the FITKO API on a user''s behalf.


  Tokens are issued from https://auth-testing.fit-connect.fitko.dev/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FITKO
provider_slug: fitko
schemes:
- description: Authentifizierungsmethode, um den Zugriff nach RFC8725 zu autorisieren
  flows:
  - flow: clientCredentials
    tokenUrl: https://auth-testing.fit-connect.fitko.dev/token
  name: OAuth2
  source: openapi/fitko-submission-api-openapi.yml
- description: Authentifizierungsmethode, um den Zugriff nach RFC8725 zu autorisieren. Nur für Wartungszwecke.
  flows:
  - flow: clientCredentials
    tokenUrl: https://auth-testing.fit-connect.fitko.dev/token
  name: InternalOAuth2
  source: openapi/fitko-submission-api-openapi.yml
scope_count: 4
scope_names:
- https://schema.fitko.de/fit-connect/oauth/scopes/manage-destinations
- https://schema.fitko.de/fit-connect/oauth/scopes/read-all-event-logs
- https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions
- https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations
scopes:
- description: Erlaubt die Verwaltung von Zustellpunkten
  flows:
  - clientCredentials
  scope: https://schema.fitko.de/fit-connect/oauth/scopes/manage-destinations
- description: Erlaubt das Lesen von Event Logs. Nur für Wartungszwecke.
  flows:
  - clientCredentials
  scope: https://schema.fitko.de/fit-connect/oauth/scopes/read-all-event-logs
- description: Erlaubt das Versenden von Einreichungen an Zustellpunkte
  flows:
  - clientCredentials
  scope: https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions
- description: Erlaubt den Abruf von Einreichungen
  flows:
  - clientCredentials
  scope: https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations
slug: fitko-scopes
source_filename: fitko-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/fitko-submission-api-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/fitko-submission-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth-testing.fit-connect.fitko.dev/token\n  description: Authentifizierungsmethode, um den Zugriff nach RFC8725 zu autorisieren\n- name: InternalOAuth2\n  source: openapi/fitko-submission-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth-testing.fit-connect.fitko.dev/token\n  description: Authentifizierungsmethode, um den Zugriff nach RFC8725 zu autorisieren. Nur für\n    Wartungszwecke.\nscopes:\n- scope: https://schema.fitko.de/fit-connect/oauth/scopes/manage-destinations\n  description: Erlaubt die Verwaltung von Zustellpunkten\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/fitko-submission-api-openapi.yml\n- scope: https://schema.fitko.de/fit-connect/oauth/scopes/read-all-event-logs\n  description: Erlaubt\
  \ das Lesen von Event Logs. Nur für Wartungszwecke.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/fitko-submission-api-openapi.yml\n- scope: https://schema.fitko.de/fit-connect/oauth/scopes/send-submissions\n  description: Erlaubt das Versenden von Einreichungen an Zustellpunkte\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/fitko-submission-api-openapi.yml\n- scope: https://schema.fitko.de/fit-connect/oauth/scopes/subscribe-destinations\n  description: Erlaubt den Abruf von Einreichungen\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/fitko-submission-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fitko/scopes/fitko-scopes.yml
summary_line: 4 scopes · clientCredentials
tags:
- Company
- Government
- Public Sector
- E-Government
- Germany
- Digital Administration
- Interoperability
token_bound: false
token_urls:
- https://auth-testing.fit-connect.fitko.dev/token
---
