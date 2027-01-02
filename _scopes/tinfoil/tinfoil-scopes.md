---
api_specs:
- filename: tinfoil-access-api-openapi.yml
  format: yaml
  label: Tinfoil Access API
  slug: tinfoil-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-access-api-openapi.yml
- filename: tinfoil-account-api-openapi.yml
  format: yaml
  label: Tinfoil Account API
  slug: tinfoil-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-account-api-openapi.yml
- filename: tinfoil-api-keys-api-openapi.yml
  format: yaml
  label: Tinfoil API keys API
  slug: tinfoil-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-api-keys-api-openapi.yml
- filename: tinfoil-bunkers-api-openapi.yml
  format: yaml
  label: Tinfoil Bunkers API
  slug: tinfoil-bunkers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-bunkers-api-openapi.yml
- filename: tinfoil-config-registry-api-openapi.yml
  format: yaml
  label: Tinfoil Config registry API
  slug: tinfoil-config-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-config-registry-api-openapi.yml
- filename: tinfoil-container-updates-api-openapi.yml
  format: yaml
  label: Tinfoil Container updates API
  slug: tinfoil-container-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-container-updates-api-openapi.yml
- filename: tinfoil-containers-api-openapi.yml
  format: yaml
  label: Tinfoil Containers API
  slug: tinfoil-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-containers-api-openapi.yml
- filename: tinfoil-github-models-api-openapi.yml
  format: yaml
  label: Tinfoil GitHub & models API
  slug: tinfoil-github-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-github-models-api-openapi.yml
- filename: tinfoil-projects-api-openapi.yml
  format: yaml
  label: Tinfoil Projects API
  slug: tinfoil-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-projects-api-openapi.yml
- filename: tinfoil-secrets-api-openapi.yml
  format: yaml
  label: Tinfoil Secrets API
  slug: tinfoil-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-secrets-api-openapi.yml
- filename: tinfoil-volumes-api-openapi.yml
  format: yaml
  label: Tinfoil Volumes API
  slug: tinfoil-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinfoil/openapi/tinfoil-volumes-api-openapi.yml
authorization_urls: []
description: Two permission systems. (1) OAuth 2.0 scope bunkers:manage, requested at https://dash.tinfoil.sh/oauth/authorize for Bunker access (omit scope for inference); documented in the Connect your Tinfoil account guide. (2) Scoped admin keys carry an allowed_actions list of route action names; the Controlplane OpenAPI lists the action each operation needs in its security requirement entries. Some routes (API key management, billing usage/time-series/transactions, validate-name) have no action and need an unscoped admin key.
docs: https://docs.tinfoil.sh/admin/admin-api#scoped-admin-keys
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Tinfoil Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Tinfoil publishes 52 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tinfoil API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tinfoil
provider_slug: tinfoil
schemes: []
scope_count: 52
scope_names:
- bunkers:manage
- auth.context
- billing.requests
- config-registry.cancel
- config-registry.publish
- config-registry.read
- config-registry.renew
- config-registry.source
- containers.connect
- containers.create
- containers.delete
- containers.deploy
- containers.hosts.read
- containers.metrics.read
- containers.projects.read
- containers.projects.settings
- containers.projects.update
- containers.read
- containers.stop
- containers.update
- containers.update.cancel
- containers.update.promote
- containers.update.read
- containers.validate
- domains.read
- domains.write
- github.build.dispatch
- github.build.read
- github.config.read
- github.config.write
- github.pulls.read
- infrastructure.limits.read
- models.create
- models.delete
- models.list
- models.read
- registry-credentials.read
- registry-credentials.write
- repositories.secrets.read
- repositories.secrets.write
- sandboxes.owner-key.read
- sandboxes.owner-key.write
- secrets.read
- secrets.write
- ssh-keys.read
- ssh-keys.write
- volumes.attach
- volumes.create
- volumes.delete
- volumes.detach
- volumes.read
- volumes.write
scopes:
- description: Read the selected account and manage only Bunkers the app created for that user in that account.
  flows: []
  scope: bunkers:manage
- description: ''
  flows: []
  scope: auth.context
- description: ''
  flows: []
  scope: billing.requests
- description: ''
  flows: []
  scope: config-registry.cancel
- description: ''
  flows: []
  scope: config-registry.publish
- description: ''
  flows: []
  scope: config-registry.read
- description: ''
  flows: []
  scope: config-registry.renew
- description: ''
  flows: []
  scope: config-registry.source
- description: ''
  flows: []
  scope: containers.connect
- description: ''
  flows: []
  scope: containers.create
- description: ''
  flows: []
  scope: containers.delete
- description: ''
  flows: []
  scope: containers.deploy
- description: ''
  flows: []
  scope: containers.hosts.read
- description: ''
  flows: []
  scope: containers.metrics.read
- description: ''
  flows: []
  scope: containers.projects.read
- description: ''
  flows: []
  scope: containers.projects.settings
- description: ''
  flows: []
  scope: containers.projects.update
- description: ''
  flows: []
  scope: containers.read
- description: ''
  flows: []
  scope: containers.stop
- description: ''
  flows: []
  scope: containers.update
- description: ''
  flows: []
  scope: containers.update.cancel
- description: ''
  flows: []
  scope: containers.update.promote
- description: ''
  flows: []
  scope: containers.update.read
- description: ''
  flows: []
  scope: containers.validate
- description: ''
  flows: []
  scope: domains.read
- description: ''
  flows: []
  scope: domains.write
- description: ''
  flows: []
  scope: github.build.dispatch
- description: ''
  flows: []
  scope: github.build.read
- description: ''
  flows: []
  scope: github.config.read
- description: ''
  flows: []
  scope: github.config.write
- description: ''
  flows: []
  scope: github.pulls.read
- description: ''
  flows: []
  scope: infrastructure.limits.read
- description: ''
  flows: []
  scope: models.create
- description: ''
  flows: []
  scope: models.delete
- description: ''
  flows: []
  scope: models.list
- description: ''
  flows: []
  scope: models.read
- description: ''
  flows: []
  scope: registry-credentials.read
- description: ''
  flows: []
  scope: registry-credentials.write
- description: ''
  flows: []
  scope: repositories.secrets.read
- description: ''
  flows: []
  scope: repositories.secrets.write
- description: ''
  flows: []
  scope: sandboxes.owner-key.read
- description: ''
  flows: []
  scope: sandboxes.owner-key.write
- description: ''
  flows: []
  scope: secrets.read
- description: ''
  flows: []
  scope: secrets.write
- description: ''
  flows: []
  scope: ssh-keys.read
- description: ''
  flows: []
  scope: ssh-keys.write
- description: ''
  flows: []
  scope: volumes.attach
- description: ''
  flows: []
  scope: volumes.create
- description: ''
  flows: []
  scope: volumes.delete
- description: ''
  flows: []
  scope: volumes.detach
- description: ''
  flows: []
  scope: volumes.read
- description: ''
  flows: []
  scope: volumes.write
slug: tinfoil-scopes
source_filename: tinfoil-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Tinfoil scopes and permissions\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.tinfoil.sh/admin/admin-api.md\ndocs: https://docs.tinfoil.sh/admin/admin-api#scoped-admin-keys\ndescription: Two permission systems. (1) OAuth 2.0 scope bunkers:manage, requested at https://dash.tinfoil.sh/oauth/authorize for Bunker access (omit scope for inference);\n  documented in the Connect your Tinfoil account guide. (2) Scoped admin keys carry an allowed_actions list of route action names; the Controlplane OpenAPI lists\n  the action each operation needs in its security requirement entries. Some routes (API key management, billing usage/time-series/transactions, validate-name) have\n  no action and need an unscoped admin key.\nscopes:\n- name: bunkers:manage\n  scheme: oauth2\n  kind: oauth2-scope\n  description: Read the selected account and manage only Bunkers the app created for that user in that account.\n  operations: []\n- name: auth.context\n  scheme: apiKey\n\
  \  kind: admin-key-action\n  operations:\n  - getAuthContext\n- name: billing.requests\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listUsageRequests\n- name: config-registry.cancel\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - cancelRegistryCandidate\n- name: config-registry.publish\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - publishRegistryRevision\n  - previewRegistrySource\n- name: config-registry.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - searchRegistryRevisions\n  - listRegistryCandidates\n  - getRegistryCandidate\n  - listRegistrySources\n  - readRegistryConfig\n  - resolveRegistryRevision\n  - searchRegistryEndorsements\n  - getRegistryEndorsement\n  - getRegistryNamespace\n  - getRegistryOrganization\n  - registryAccount\n- name: config-registry.renew\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - setRegistryRenewal\n- name: config-registry.source\n  scheme: apiKey\n  kind: admin-key-action\n\
  \  operations:\n  - setRegistrySource\n  - clearRegistrySource\n- name: containers.connect\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - ownerAttestation\n- name: containers.create\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - createContainer\n- name: containers.delete\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - deleteContainer\n- name: containers.deploy\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - deployContainer\n- name: containers.hosts.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listHosts\n- name: containers.metrics.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - getContainerMetrics\n- name: containers.projects.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listContainerProjects\n- name: containers.projects.settings\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - patchContainerProject\n- name: containers.projects.update\n  scheme:\
  \ apiKey\n  kind: admin-key-action\n  operations:\n  - updateContainerProjectInstances\n  - planContainerProjectUpdate\n- name: containers.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listContainers\n  - getContainer\n- name: containers.stop\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - stopContainer\n- name: containers.update\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - setPerimeterAutoStop\n  - updateContainer\n  - planContainerUpdate\n- name: containers.update.cancel\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - cancelContainerUpdate\n- name: containers.update.promote\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - promoteContainerUpdate\n- name: containers.update.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - getContainerUpdateStatus\n- name: containers.validate\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - validateContainerConfig\n- name: domains.read\n\
  \  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listDomains\n- name: domains.write\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - createDomain\n  - verifyDomain\n  - deleteDomain\n- name: github.build.dispatch\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - dispatchRepoBuild\n- name: github.build.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - getRepoBuildInfo\n  - getRepoBuildStatus\n- name: github.config.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - getRepoConfig\n- name: github.config.write\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - createRepoConfigPR\n- name: github.pulls.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - getRepoPullRequest\n- name: infrastructure.limits.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - getInfrastructureLimits\n- name: models.create\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - wrapModel\n\
  - name: models.delete\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - deleteWrap\n- name: models.list\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listWrapJobs\n- name: models.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - getWrapStatus\n- name: registry-credentials.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listRegistryCredentials\n- name: registry-credentials.write\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - updateRegistryCredentials\n  - deleteRegistryCredentials\n- name: repositories.secrets.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listRepoSecrets\n  - getRepoSecret\n- name: repositories.secrets.write\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - createRepoSecret\n  - updateRepoSecret\n  - deleteRepoSecret\n- name: sandboxes.owner-key.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - getSandboxOwnerKey\n- name: sandboxes.owner-key.write\n\
  \  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - putSandboxOwnerKey\n  - deleteSandboxOwnerKey\n- name: secrets.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listSecrets\n  - getSecret\n- name: secrets.write\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - createSecret\n  - updateSecret\n  - deleteSecret\n- name: ssh-keys.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listSSHKeys\n- name: ssh-keys.write\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - createSSHKey\n  - deleteSSHKey\n- name: volumes.attach\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - putContainerVolume\n- name: volumes.create\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - createVolume\n- name: volumes.delete\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - deleteVolume\n- name: volumes.detach\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - detachContainerVolume\n- name:\
  \ volumes.read\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - listVolumes\n- name: volumes.write\n  scheme: apiKey\n  kind: admin-key-action\n  operations:\n  - renameVolume\ndocs_more:\n- https://docs.tinfoil.sh/guides/connect-tinfoil-account\n"
source_yaml_url: https://artifacts.apis.io/tinfoil/scopes/tinfoil-scopes.yml
summary_line: 52 scopes
tags:
- Company
- Artificial Intelligence
- Confidential Computing
- Privacy
- Inference
- Secure Enclaves
- Attestation
- LLM
- Containers
- AI Agents
token_bound: false
token_urls: []
---
