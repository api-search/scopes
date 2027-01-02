---
authorization_urls: []
description: ''
docs: https://docs.1up.health/docs/patient-access/dev-implementation
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Zing Health Scopes
name_suffix: OAuth Scopes
note: Scopes are documented by 1upHealth for its Patient Access platform; the Flexpa directory entry for Zing Health lists the scopes Flexpa actually requests for this endpoint ("launch/patient patient/*.read offline_access openid fhirUser").
oauth_evidence: true
overview: 'Zing Health publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Zing Health API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Zing Health
provider_slug: zing-health
schemes: []
scope_count: 6
scope_names:
- patient/*.read
- user/*.read
- launch/patient
- openid
- offline_access
- fhirUser
scopes:
- description: Read-only permission to all of the available FHIR resources for the authenticated member.
  flows: []
  scope: patient/*.read
- description: Read-only permission to resources for the specified user.
  flows: []
  scope: user/*.read
- description: Permission to request patient context when launching outside of an EHR.
  flows: []
  scope: launch/patient
- description: Permission to request information about the current logged-in user.
  flows: []
  scope: openid
- description: Requested by Flexpa for this endpoint (refresh token); listed in the Flexpa directory, not in 1upHealth's supported-scopes list.
  flows: []
  scope: offline_access
- description: Requested by Flexpa for this endpoint; listed in the Flexpa directory, not in 1upHealth's supported-scopes list.
  flows: []
  scope: fhirUser
slug: zing-health-scopes
source_filename: zing-health-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: searched\nsource:\n- https://docs.1up.health/docs/patient-access/dev-implementation\n- https://www.flexpa.com/docs/network/directory/dfdee388-52d5-4638-85d8-358e4db1feda\ndocs: https://docs.1up.health/docs/patient-access/dev-implementation\nnote: Scopes are documented by 1upHealth for its Patient Access platform; the Flexpa directory entry for Zing Health lists\n  the scopes Flexpa actually requests for this endpoint (\"launch/patient patient/*.read offline_access openid fhirUser\").\nscopes:\n- name: patient/*.read\n  description: Read-only permission to all of the available FHIR resources for the authenticated member.\n- name: user/*.read\n  description: Read-only permission to resources for the specified user.\n- name: launch/patient\n  description: Permission to request patient context when launching outside of an EHR.\n- name: openid\n  description: Permission to request information about the current logged-in user.\n- name: offline_access\n\
  \  description: Requested by Flexpa for this endpoint (refresh token); listed in the Flexpa directory, not in 1upHealth's\n    supported-scopes list.\n  source: https://www.flexpa.com/docs/network/directory/dfdee388-52d5-4638-85d8-358e4db1feda\n- name: fhirUser\n  description: Requested by Flexpa for this endpoint; listed in the Flexpa directory, not in 1upHealth's supported-scopes\n    list.\n  source: https://www.flexpa.com/docs/network/directory/dfdee388-52d5-4638-85d8-358e4db1feda\n"
source_yaml_url: https://artifacts.apis.io/zing-health/scopes/zing-health-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Healthcare
- Health Insurance
- Medicare Advantage
- Health Plans
- Insurance
token_bound: false
token_urls: []
---
