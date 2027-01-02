---
api_specs:
- filename: tieriv-fms-map-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Map API
  slug: tieriv-fms-map-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-map-api-api-openapi.yml
- filename: tieriv-fms-project-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Project API
  slug: tieriv-fms-project-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-project-api-api-openapi.yml
- filename: tieriv-fms-schedule-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Schedule API
  slug: tieriv-fms-schedule-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-schedule-api-api-openapi.yml
- filename: tieriv-fms-vehicle-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS Vehicle API
  slug: tieriv-fms-vehicle-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-vehicle-api-api-openapi.yml
- filename: tieriv-fms-websocket-api-api-openapi.yml
  format: yaml
  label: TIER IV FMS WebSocket API
  slug: tieriv-fms-websocket-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tieriv/openapi/tieriv-fms-websocket-api-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.web.auto/developers-guides/auth/introduction
flows: []
kind: oauth-scopes
layout: scope
method: derived
name: TIER IV Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares an http bearer (JWT) scheme, while the docs describe Web.Auto Auth as an OAuth 2.0 authorization server (Client Credentials Flow). Each FMS operation's description lists a "Required Scope" as a resource-scoped permission string of the form <project_id>:environment:<environment_id>=<Action> (or <project_id>:vehicle:<vehicle_id>=<Action>). Scopes below are copied from those descriptions.
oauth_evidence: true
overview: 'TIER IV publishes 20 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the TIER IV API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TIER IV
provider_slug: tieriv
schemes: []
scope_count: 20
scope_names:
- Describe
- DescribePlace
- SearchRoute
- DescribeRoute
- CreateBasicSchedule
- CreateScheduleWithExpiration
- CreateLoopSchedule
- DescribeSchedule
- CancelSchedule
- DescribeVehicleMetadata
- DescribeVehicleTelemetry
- CreateVehicle
- UpdateVehicleName
- UpdateVehicleCanStart
- UpdateVehicleAcceptableOrder
- UpdateVehicleEnvironment
- UpdateVehicleDescription
- UpdateVehicleInitialPoint
- StartVehicle
- OperateVehicleDoor
scopes:
- description: ''
  flows: []
  scope: Describe
- description: ''
  flows: []
  scope: DescribePlace
- description: ''
  flows: []
  scope: SearchRoute
- description: ''
  flows: []
  scope: DescribeRoute
- description: ''
  flows: []
  scope: CreateBasicSchedule
- description: ''
  flows: []
  scope: CreateScheduleWithExpiration
- description: ''
  flows: []
  scope: CreateLoopSchedule
- description: ''
  flows: []
  scope: DescribeSchedule
- description: ''
  flows: []
  scope: CancelSchedule
- description: ''
  flows: []
  scope: DescribeVehicleMetadata
- description: ''
  flows: []
  scope: DescribeVehicleTelemetry
- description: ''
  flows: []
  scope: CreateVehicle
- description: ''
  flows: []
  scope: UpdateVehicleName
- description: ''
  flows: []
  scope: UpdateVehicleCanStart
- description: ''
  flows: []
  scope: UpdateVehicleAcceptableOrder
- description: ''
  flows: []
  scope: UpdateVehicleEnvironment
- description: ''
  flows: []
  scope: UpdateVehicleDescription
- description: ''
  flows: []
  scope: UpdateVehicleInitialPoint
- description: ''
  flows: []
  scope: StartVehicle
- description: ''
  flows: []
  scope: OperateVehicleDoor
slug: tieriv-scopes
source_filename: tieriv-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: derived

  source: openapi/tieriv-fms-api-openapi.yml

  docs: https://docs.web.auto/developers-guides/auth/introduction

  note: The OpenAPI declares an http bearer (JWT) scheme, while the docs describe Web.Auto Auth as an OAuth 2.0 authorization server (Client Credentials Flow). Each FMS operation''s description lists a "Required Scope" as a resource-scoped permission string of the form <project_id>:environment:<environment_id>=<Action> (or <project_id>:vehicle:<vehicle_id>=<Action>). Scopes below are copied from those descriptions.

  scope_format: <project_id>:environment:<environment_id>=<Action> | <project_id>:vehicle:<vehicle_id>=<Action>

  scopes:

  - {name: Describe, resource: environment, operations: [getEnvironment]}

  - {name: DescribePlace, resource: environment, operations: [getPlaceList]}

  - {name: SearchRoute, resource: environment, operations: [searchRoute]}

  - {name: DescribeRoute, resource: environment, operations: [getRoute]}

  - {name: CreateBasicSchedule, resource: environment|vehicle, operations: [registerSchedule, registerEnvironmentVehicleSchedule]}

  - {name: CreateScheduleWithExpiration, resource: environment|vehicle, operations: [registerSchedule, registerEnvironmentVehicleSchedule]}

  - {name: CreateLoopSchedule, resource: environment|vehicle, operations: [registerSchedule, registerEnvironmentVehicleSchedule]}

  - {name: DescribeSchedule, resource: environment, operations: [getEnvironmentScheduleList, getSchedule, getEnvironmentVehicleScheduleList, getEnvironmentVehicleActiveSchedule, availableVehicles]}

  - {name: CancelSchedule, resource: environment, operations: [requestCancel]}

  - {name: DescribeVehicleMetadata, resource: environment, operations: [getEnvironmentVehicleList, getEnvironmentVehicle]}

  - {name: DescribeVehicleTelemetry, resource: environment, operations: [getEnvironmentVehicleList, getEnvironmentVehicle]}

  - {name: CreateVehicle, resource: environment, operations: [patchEnvironmentVehicle]}

  - {name: UpdateVehicleName, resource: environment, operations: [patchEnvironmentVehicle]}

  - {name: UpdateVehicleCanStart, resource: environment, operations: [patchEnvironmentVehicle]}

  - {name: UpdateVehicleAcceptableOrder, resource: environment, operations: [patchEnvironmentVehicle]}

  - {name: UpdateVehicleEnvironment, resource: environment, operations: [patchEnvironmentVehicle]}

  - {name: UpdateVehicleDescription, resource: environment, operations: [patchEnvironmentVehicle]}

  - {name: UpdateVehicleInitialPoint, resource: environment, operations: [patchEnvironmentVehicle]}

  - {name: StartVehicle, resource: environment|vehicle, operations: [requestEnvironmentVehicleStart]}

  - {name: OperateVehicleDoor, resource: environment, operations: [operateEnvironmentVehicleDoors]}

  '
source_yaml_url: https://artifacts.apis.io/tieriv/scopes/tieriv-scopes.yml
summary_line: 20 scopes
tags:
- Company
- Autonomous Driving
- Automotive
- Mobility
- Open Source
- Autoware
- Robotics
- Japan
token_bound: false
token_urls: []
---
