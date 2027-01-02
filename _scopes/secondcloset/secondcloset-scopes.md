---
api_specs:
- filename: secondcloset-labels-api-openapi.yml
  format: yaml
  label: Second Closet Labels API
  slug: secondcloset-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-labels-api-openapi.yml
- filename: secondcloset-orders-api-openapi.yml
  format: yaml
  label: Second Closet Orders API
  slug: secondcloset-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-orders-api-openapi.yml
- filename: secondcloset-rates-api-openapi.yml
  format: yaml
  label: Second Closet Rates API
  slug: secondcloset-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-rates-api-openapi.yml
- filename: secondcloset-service-accounts-tokens-api-openapi.yml
  format: yaml
  label: Second Closet Service Accounts & Tokens API
  slug: secondcloset-service-accounts-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-service-accounts-tokens-api-openapi.yml
- filename: secondcloset-tracking-api-openapi.yml
  format: yaml
  label: Second Closet Tracking API
  slug: secondcloset-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secondcloset/openapi/secondcloset-tracking-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Second Closet Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Second Closet uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from /oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Second Closet
provider_slug: secondcloset
schemes:
- description: "The GoBolt Parcel APIs use the [OAuth 2.0 protocol](https://www.oauth.com/oauth2-servers/access-tokens/) for authentication and authorization. GoBolt supports the [client credentials](https://www.oauth.com/oauth2-servers/access-tokens/) grant type for Oauth 2.0 \n\nBefore authenticating with the APIs listed in this document, you must have a GoBolt Parcel `user account` created with your email and password.\n\n### Basic Steps\n\nAll applications follow a basic pattern when accessing a GoBolt Parcel API using OAuth 2.0. At a high level, you will follow four steps:\n\n#### 1. Create a. OAuth 2.0 Service User\n\nA service user is a special type of GoBolt user intended to represent a non-human user that needs to authenticate and be authorized to access data in GoBolt Parcel APIs.\nIt is crucial that you use a service user account to access GoBolt Parcel APIs in your client applications. This way, your GoBolt Parcel integration will be protected from changes in your user accounts\
    \ such as password resets or account deactivations.\n\nIn this step, you will exchange your user account credentials (email & password) for service account credentials. There are two ways of doing so:\n\n  1. Using the [Create A Service Account](#tag/Service-Accounts-and-Tokens/paths/~1users~1service/post) API\n  2. Using the [GoBolt Parcel Portal](https://www.demo.boxknight.com/serviceUser)\n  \n#### 2. Use your service user to obtain an access token\n\nNext, to access GoBolt Parcel APIs, your client application must use a service account created in Step 1 to obtain an `access_token`. By calling the [Request Access Token](#tag/Service-Accounts-and-Tokens/paths/~1oauth~1token/post) API, you will be able to exchange your service account's client_id (username) and client_secret(password) for a token.\n\n#### 3. Send the access token to our APIs\n\nOnce your application has received an `access-token`, it needs to send the token in every subsequent API request in an [HTTP Authorization request\
    \ header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization)\n\n#### 4. Refresh the access token, if necessary.\n\nAccess tokens have limited lifetimes. If your application needs access to a GoBolt Parcel endpoint beyond the lifetime of a single access token, it can obtain a refresh token. A refresh token allows your application to obtain new access tokens."
  flows:
  - flow: clientCredentials
    tokenUrl: /oauth/token
  name: OAuth2
  source: openapi/secondcloset-parcel-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: secondcloset-scopes
source_filename: secondcloset-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: none\nsource: openapi/secondcloset-parcel-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/secondcloset-parcel-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /oauth/token\n  description: \"The GoBolt Parcel APIs use the [OAuth 2.0 protocol](https://www.oauth.com/oauth2-servers/access-tokens/)\\\n    \\ for authentication and authorization. GoBolt supports the [client credentials](https://www.oauth.com/oauth2-servers/access-tokens/)\\\n    \\ grant type for Oauth 2.0 \\n\\nBefore authenticating with the APIs listed in this document,\\\n    \\ you must have a GoBolt Parcel `user account` created with your email and password.\\n\\n\\\n    ### Basic Steps\\n\\nAll applications follow a basic pattern when accessing a GoBolt Parcel\\\n    \\ API using OAuth 2.0. At a high level, you will follow four steps:\\n\\n#### 1. Create a.\\\n    \\ OAuth 2.0 Service User\\n\\nA service user is a special type of GoBolt user intended\
  \ to\\\n    \\ represent a non-human user that needs to authenticate and be authorized to access data\\\n    \\ in GoBolt Parcel APIs.\\nIt is crucial that you use a service user account to access GoBolt\\\n    \\ Parcel APIs in your client applications. This way, your GoBolt Parcel integration will\\\n    \\ be protected from changes in your user accounts such as password resets or account deactivations.\\n\\\n    \\nIn this step, you will exchange your user account credentials (email & password) for service\\\n    \\ account credentials. There are two ways of doing so:\\n\\n  1. Using the [Create A Service\\\n    \\ Account](#tag/Service-Accounts-and-Tokens/paths/~1users~1service/post) API\\n  2. Using\\\n    \\ the [GoBolt Parcel Portal](https://www.demo.boxknight.com/serviceUser)\\n  \\n#### 2. Use\\\n    \\ your service user to obtain an access token\\n\\nNext, to access GoBolt Parcel APIs, your\\\n    \\ client application must use a service account created in Step 1 to obtain an\
  \ `access_token`.\\\n    \\ By calling the [Request Access Token](#tag/Service-Accounts-and-Tokens/paths/~1oauth~1token/post)\\\n    \\ API, you will be able to exchange your service account's client_id (username) and client_secret(password)\\\n    \\ for a token.\\n\\n#### 3. Send the access token to our APIs\\n\\nOnce your application has\\\n    \\ received an `access-token`, it needs to send the token in every subsequent API request\\\n    \\ in an [HTTP Authorization request header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization)\\n\\\n    \\n#### 4. Refresh the access token, if necessary.\\n\\nAccess tokens have limited lifetimes.\\\n    \\ If your application needs access to a GoBolt Parcel endpoint beyond the lifetime of a\\\n    \\ single access token, it can obtain a refresh token. A refresh token allows your application\\\n    \\ to obtain new access tokens.\"\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security\
  \ requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/secondcloset/scopes/secondcloset-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Self Storage
- Logistics
- Fulfillment
- Last Mile Delivery
- Canada
token_bound: false
token_urls:
- /oauth/token
---
