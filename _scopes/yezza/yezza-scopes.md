---
api_specs:
- filename: yezza-appointments-api-openapi.yml
  format: yaml
  label: Yezza Appointments API
  slug: yezza-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-appointments-api-openapi.yml
- filename: yezza-custom-fields-api-openapi.yml
  format: yaml
  label: Yezza Custom fields API
  slug: yezza-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-custom-fields-api-openapi.yml
- filename: yezza-medications-api-openapi.yml
  format: yaml
  label: Yezza Medications API
  slug: yezza-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-medications-api-openapi.yml
- filename: yezza-patients-api-openapi.yml
  format: yaml
  label: Yezza Patients API
  slug: yezza-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-patients-api-openapi.yml
- filename: yezza-registrations-api-openapi.yml
  format: yaml
  label: Yezza Registrations API
  slug: yezza-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-registrations-api-openapi.yml
- filename: yezza-relationships-api-openapi.yml
  format: yaml
  label: Yezza Relationships API
  slug: yezza-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-relationships-api-openapi.yml
- filename: yezza-services-api-openapi.yml
  format: yaml
  label: Yezza Services API
  slug: yezza-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-services-api-openapi.yml
- filename: yezza-vital-signs-api-openapi.yml
  format: yaml
  label: Yezza Vital signs API
  slug: yezza-vital-signs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yezza/openapi/yezza-vital-signs-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developer.yezza.com/
flows: []
kind: oauth-scopes
layout: scope
method: derived
name: Yezza Scopes
name_suffix: OAuth Scopes
note: Yezza does not use OAuth. Scopes are permissions attached to a gateway API key (X-Api-Key) when it is created in the developer.yezza.com console ("Pick at least one permission."); a call outside the key's scopes returns 403 "Insufficient scope". The console loads its full permission list dynamically from an authenticated endpoint, which was not called; this list is what the published contract names.
oauth_evidence: true
overview: 'Yezza publishes 15 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Yezza API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Yezza
provider_slug: yezza
schemes: []
scope_count: 15
scope_names:
- active_medications:read
- active_medications:write
- appointments:read
- appointments:write
- consultations:write
- patient_custom_fields:read
- patient_custom_fields:write
- patient_relationships:read
- patient_relationships:write
- patients:read
- patients:write
- registrations:read
- registrations:write
- relationship_options:read
- services:read
scopes:
- description: Read access to active medications
  flows: []
  scope: active_medications:read
- description: Write access to active medications
  flows: []
  scope: active_medications:write
- description: Read access to appointments
  flows: []
  scope: appointments:read
- description: Write access to appointments
  flows: []
  scope: appointments:write
- description: Write access to consultations
  flows: []
  scope: consultations:write
- description: Read access to patient custom fields
  flows: []
  scope: patient_custom_fields:read
- description: Write access to patient custom fields
  flows: []
  scope: patient_custom_fields:write
- description: Read access to patient relationships
  flows: []
  scope: patient_relationships:read
- description: Write access to patient relationships
  flows: []
  scope: patient_relationships:write
- description: Read access to patients
  flows: []
  scope: patients:read
- description: Write access to patients
  flows: []
  scope: patients:write
- description: Read access to registrations
  flows: []
  scope: registrations:read
- description: Write access to registrations
  flows: []
  scope: registrations:write
- description: Read access to relationship options
  flows: []
  scope: relationship_options:read
- description: Read access to services
  flows: []
  scope: services:read
slug: yezza-scopes
source_filename: yezza-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/_original/yezza-openapi.json (per-operation \"Requires the `<scope>` scope.\" descriptions); https://developer.yezza.com/ (API Console key-creation permission picker)\nname: Yezza API key permissions\nnote: Yezza does not use OAuth. Scopes are permissions attached to a gateway API key (X-Api-Key) when it is created in the developer.yezza.com console (\"Pick at least one permission.\"); a call outside the\n  key's scopes returns 403 \"Insufficient scope\". The console loads its full permission list dynamically from an authenticated endpoint, which was not called; this list is what the published contract names.\nscheme: ApiKeyAuth\ndocs: https://developer.yezza.com/\nscopes:\n- name: active_medications:read\n  description: Read access to active medications\n  operations:\n  - GET /v1/active_medications\n- name: active_medications:write\n  description: Write access to active medications\n  operations:\n  - POST /v1/active_medications\n\
  \  - DELETE /v1/active_medications/{id}\n- name: appointments:read\n  description: Read access to appointments\n  operations:\n  - GET /v1/appointments\n  - GET /v1/appointments/{id}\n  - POST /v1/appointments/recur_slots\n  - POST /v1/appointments/combo_slots\n- name: appointments:write\n  description: Write access to appointments\n  operations:\n  - POST /v1/appointments\n  - PATCH /v1/appointments/{id}\n  - PATCH /v1/appointments/{id}/reschedule\n  - POST /v1/appointments/{id}/send_email\n- name: consultations:write\n  description: Write access to consultations\n  operations:\n  - POST /v1/consultations/{pid}/vital_signs\n  - PATCH /v1/consultations/{pid}/vital_signs/{id}\n  - DELETE /v1/consultations/{pid}/vital_signs/{id}\n- name: patient_custom_fields:read\n  description: Read access to patient custom fields\n  operations:\n  - GET /v1/patient_custom_fields\n- name: patient_custom_fields:write\n  description: Write access to patient custom fields\n  operations:\n  - POST /v1/patient_custom_fields\n\
  \  - PATCH /v1/patient_custom_fields/{id}\n  - DELETE /v1/patient_custom_fields/{id}\n- name: patient_relationships:read\n  description: Read access to patient relationships\n  operations:\n  - GET /v1/patient_relationships\n- name: patient_relationships:write\n  description: Write access to patient relationships\n  operations:\n  - POST /v1/patient_relationships\n  - DELETE /v1/patient_relationships/{id}\n- name: patients:read\n  description: Read access to patients\n  operations:\n  - GET /v1/patients\n  - GET /v1/patients/{id}\n  - GET /v1/patients/{id}/record\n  - GET /v1/patients/{id}/histories\n  - GET /v1/patients/{id}/histories/{lead_pid}\n  - GET /v1/patients/{id}/vital_signs\n  - GET /v1/patients/{id}/custom_data\n  - GET /v1/patients/{id}/documents\n  - GET /v1/patients/{id}/attachments\n- name: patients:write\n  description: Write access to patients\n  operations:\n  - POST /v1/patients\n  - PATCH /v1/patients/{id}\n  - PUT /v1/patients/{id}\n  - DELETE /v1/patients/{id}\n\
  \  - POST /v1/patients/{id}/merge\n  - PATCH /v1/patients/{id}/record\n  - PUT /v1/patients/{id}/record\n  - POST /v1/patients/{id}/custom_data\n- name: registrations:read\n  description: Read access to registrations\n  operations:\n  - GET /v1/registrations\n  - GET /v1/registrations/{lead_pid}\n  - GET /v1/registrations/stats\n  - GET /v1/registrations/available_seats\n- name: registrations:write\n  description: Write access to registrations\n  operations:\n  - POST /v1/registrations\n  - PATCH /v1/registrations/{lead_pid}\n  - DELETE /v1/registrations/{lead_pid}\n- name: relationship_options:read\n  description: Read access to relationship options\n  operations:\n  - GET /v1/relationship_options\n- name: services:read\n  description: Read access to services\n  operations:\n  - GET /v1/services\n  - GET /v1/services/{id}\n"
source_yaml_url: https://artifacts.apis.io/yezza/scopes/yezza-scopes.yml
summary_line: 15 scopes
tags:
- Company
- Healthcare
- Clinic Management
- Electronic Health Records
- Practice Management
- Software-as-a-Service
- Malaysia
- E-Invoicing
token_bound: false
token_urls: []
---
