---
api_specs:
- filename: salesforce-commerce-cloud-shopper-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Shopper API
  slug: salesforce-commerce-cloud-shopper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-shopper-api-openapi.yml
- filename: salesforce-commerce-cloud-tenants-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Tenants API
  slug: salesforce-commerce-cloud-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-tenants-api-openapi.yml
- filename: salesforce-commerce-cloud-turnstile-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Turnstile API
  slug: salesforce-commerce-cloud-turnstile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-turnstile-api-openapi.yml
- filename: salesforce-commerce-cloud-organizations-api-openapi.yml
  format: yaml
  label: Salesforce Commerce Cloud Organizations API
  slug: salesforce-commerce-cloud-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesforce-commerce-cloud/openapi/salesforce-commerce-cloud-organizations-api-openapi.yml
authorization_urls:
- https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
- https://account.demandware.com/dwsso/oauth2/authorize
description: ''
docs: ''
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Salesforce Commerce Cloud Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Salesforce Commerce Cloud publishes 52 OAuth 2.0 scopes via the clientCredentials and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Salesforce Commerce Cloud API on a user''s behalf.


  Tokens are issued from https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Salesforce Commerce Cloud
provider_slug: salesforce-commerce-cloud
schemes:
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both OCAPI and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-auth-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-campaigns-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-catalogs-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-coupons-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-customers-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-gift-certificates-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-orders-api-openapi.yml
- description: "`ShopperTokenTsob` (TSOB = trusted system on behalf) is a child of the `ShopperToken` security scheme and extends the functionality of `ShopperToken` for specific use cases. \nA token of type `ShopperTokenTsob` allows you to access Shopper API endpoints, including OCAPI and B2C Commerce API for headless applications. \nOther than endpoints that require this specific subtype, you can access all other endpoints secured by the `ShopperToken` parent scheme with a `ShopperTokenTsob`.\nTo learn how to get a `ShopperTokenTsob` token, see [getTrustedSystemAccessToken](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:getTrustedSystemAccessToken)."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/trusted-system/token
  name: ShopperTokenTsob
  source: openapi/salesforce-commerce-cloud-orders-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-products-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-promotions-api-openapi.yml
- description: 'ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements.

    For a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    A shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.

    The `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-availability-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-availability-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both OCAPI and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml
- description: '`RegisteredShopperToken` is a child of the `ShopperToken` security scheme and restricts access to a **registered (authenticated) shopper**. Access is only granted to a shopper token that represents a registered shopper; a guest shopper token is rejected.

    Endpoints secured with `RegisteredShopperToken` operate on identity-bound resources of a registered shopper, such as their addresses, payment instruments, password, or saved product lists. Besides these endpoints that require this specific subtype, all other endpoints secured by the `ShopperToken` parent scheme can be accessed with a `RegisteredShopperToken`.

    To get a `RegisteredShopperToken`, the shopper must authenticate with SLAS (for example, through the authorization code flow or the [login endpoint](https://developer.salesforce.com/docs/commerce/commerce-api/references/auth?meta=authenticateCustomer)). For details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).'
  flows:
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: RegisteredShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml
- description: "`ShopperTokenTaob` (Taob = trusted agent on behalf) is a child of the `ShopperToken` security scheme and extends the functionality of `ShopperToken` for specific use cases. \nA token of type `ShopperTokenTaob` allows you to access Shopper API endpoints, including OCAPI and Salesforce Commerce API for headless applications. Besides endpoints that require this specific subtype, all other endpoints secured by the `ShopperToken` parent scheme can be accessed with a `ShopperTokenTaob`.\nTo get a `ShopperTokenTaob` token, a `Taob` session needs to be created first (see [getTrustedAgentAuthorizationToken](https://developer.salesforce.com/docs/commerce/commerce-api/references/shopper-login?meta=getTrustedAgentAuthorizationToken)). \nAfterwards the `ShopperTokenTaob` token can be gained (see [getTrustedAgentAccessToken](https://developer.salesforce.com/docs/commerce/commerce-api/references/shopper-login?meta=getTrustedAgentAccessToken)).\nFor more information regarding the `Taob`\
    \ flow see also [Trusted Agent Authorization](https://developer.salesforce.com/docs/commerce/commerce-api/guide/slas-trusted-agent.html)."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/trusted-agent/token
  name: ShopperTokenTaob
  source: openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-consents-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-consents-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-context-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-context-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml
- description: '`RegisteredShopperToken` is a child of the `ShopperToken` security scheme and restricts access to a **registered (authenticated) shopper**. Access is only granted to a shopper token that represents a registered shopper; a guest shopper token is rejected.

    Endpoints secured with `RegisteredShopperToken` operate on identity-bound resources of a registered shopper, such as their addresses, payment instruments, password, or saved product lists. Besides these endpoints that require this specific subtype, all other endpoints secured by the `ShopperToken` parent scheme can be accessed with a `RegisteredShopperToken`.

    To get a `RegisteredShopperToken`, the shopper must authenticate with SLAS (for example, through the authorization code flow or the [login endpoint](https://developer.salesforce.com/docs/commerce/commerce-api/references/auth?meta=authenticateCustomer)). For details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).'
  flows:
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: RegisteredShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml
- description: 'ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements.

    For a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    A shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.

    The `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-experience-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-experience-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both OCAPI and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml
- description: "`ShopperTokenTsob` (Tsob = trusted system on behalf) is a child of the `ShopperToken` security scheme and extends the functionality of `ShopperToken` for specific use cases. \nA token of type `ShopperTokenTsob` allows you to access Shopper API endpoints, including OCAPI and Salesforce Commerce API for headless applications. \nBesides endpoints that require this specific subtype, all other endpoints secured by the `ShopperToken` parent scheme can be accessed with a `ShopperTokenTsob`.\nTo learn how to get a `ShopperTokenTsob` token, see [getTrustedSystemAccessToken](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:getTrustedSystemAccessToken)."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/trusted-system/token
  name: ShopperTokenTsob
  source: openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both OCAPI and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-payments-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-payments-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-products-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-products-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-promotions-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-promotions-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-search-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-search-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-seo-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-seo-api-openapi.yml
- description: "ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements. \nFor a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\nA shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\nThe `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token."
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  - authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
  name: ShopperToken
  source: openapi/salesforce-commerce-cloud-shopper-stores-api-openapi.yml
- description: 'ShopperClientContextToken is a separate security scheme used to track and validate client context information.

    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.

    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).

    This token allows access to Shopper API endpoints for guest shoppers only.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
  name: ShopperClientContextToken
  source: openapi/salesforce-commerce-cloud-shopper-stores-api-openapi.yml
- description: AccountManager OAuth 2.0 bearer token Authentication.
  flows:
  - flow: clientCredentials
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  - authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token
  name: AmOAuth2
  source: openapi/salesforce-commerce-cloud-zones-api-openapi.yml
scope_count: 52
scope_names:
- sfcc.catalogs
- sfcc.catalogs.rw
- sfcc.cdn-zones
- sfcc.cdn-zones.rw
- sfcc.customergroups
- sfcc.customergroups.rw
- sfcc.customerlists
- sfcc.customerlists.rw
- sfcc.gift-certificates
- sfcc.gift-certificates.rw
- sfcc.orders
- sfcc.orders.rw
- sfcc.products
- sfcc.products.rw
- sfcc.promotions
- sfcc.promotions.rw
- sfcc.pwdless_login
- sfcc.session_bridge
- sfcc.shopper-availability
- sfcc.shopper-baskets-orders
- sfcc.shopper-baskets-orders.rw
- sfcc.shopper-categories
- sfcc.shopper-consents
- sfcc.shopper-consents.rw
- sfcc.shopper-context
- sfcc.shopper-context.rw
- sfcc.shopper-customers.login
- sfcc.shopper-customers.register
- sfcc.shopper-experience
- sfcc.shopper-experience.contents
- sfcc.shopper-experience.folders
- sfcc.shopper-experience.pages
- sfcc.shopper-experience.qualifiers
- sfcc.shopper-myaccount
- sfcc.shopper-myaccount.addresses
- sfcc.shopper-myaccount.addresses.rw
- sfcc.shopper-myaccount.baskets
- sfcc.shopper-myaccount.orders
- sfcc.shopper-myaccount.paymentinstruments
- sfcc.shopper-myaccount.paymentinstruments.rw
- sfcc.shopper-myaccount.productlists
- sfcc.shopper-myaccount.productlists.rw
- sfcc.shopper-myaccount.rw
- sfcc.shopper-product-search
- sfcc.shopper-productlists
- sfcc.shopper-products
- sfcc.shopper-promotions
- sfcc.shopper-seo
- sfcc.shopper-standard
- sfcc.shopper-stores
- sfcc.ta_ext_on_behalf_of
- sfcc.ts_ext_on_behalf_of
scopes:
- description: catalogs scope READONLY
  flows:
  - clientCredentials
  scope: sfcc.catalogs
- description: catalogs scope
  flows:
  - clientCredentials
  scope: sfcc.catalogs.rw
- description: CDN API Scope READONLY
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.cdn-zones
- description: CDN API Scope
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.cdn-zones.rw
- description: Customer Groups scope READONLY
  flows:
  - clientCredentials
  scope: sfcc.customergroups
- description: Customer Groups scope
  flows:
  - clientCredentials
  scope: sfcc.customergroups.rw
- description: Customer Lists scope READONLY
  flows:
  - clientCredentials
  scope: sfcc.customerlists
- description: Customer Lists scope
  flows:
  - clientCredentials
  scope: sfcc.customerlists.rw
- description: gift certificate READONLY
  flows:
  - clientCredentials
  scope: sfcc.gift-certificates
- description: gift certificate read/write
  flows:
  - clientCredentials
  scope: sfcc.gift-certificates.rw
- description: Scope granting read access to order endpoints
  flows:
  - clientCredentials
  scope: sfcc.orders
- description: Scope granting read and write access to order endpoints
  flows:
  - clientCredentials
  scope: sfcc.orders.rw
- description: Product scope READONLY
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.products
- description: Product scope
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.products.rw
- description: promotions READONLY
  flows:
  - clientCredentials
  scope: sfcc.promotions
- description: promotions read/write
  flows:
  - clientCredentials
  scope: sfcc.promotions.rw
- description: Passwordless Login scope
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.pwdless_login
- description: Session Bridge scope
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.session_bridge
- description: scope granting read-access to shopper availability endpoints
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-availability
- description: Scope granting read-access to shopper basket or orders endpoints
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-baskets-orders
- description: Scope granting read and write access to shopper basket or orders endpoints
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-baskets-orders.rw
- description: scope granting read-access to category endpoints
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-categories
- description: Allows read operations on shopper consents
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-consents
- description: Allows read/write operations on shopper consents
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-consents.rw
- description: Shopper Context READONLY
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-context
- description: Shopper Context
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-context.rw
- description: Shopper Customers Login scope READONLY
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-customers.login
- description: Shopper Customers Register scope READONLY
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-customers.register
- description: Shopper Experience scope READONLY
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-experience
- description: Shopper Experience scope READONLY for contents
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-experience.contents
- description: Shopper Experience scope READONLY for folders
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-experience.folders
- description: Shopper Experience scope READONLY for pages
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-experience.pages
- description: Shopper Experience scope for resolving qualifiers
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-experience.qualifiers
- description: Shopper MyAccount scope READONLY
  flows:
  - authorizationCode
  scope: sfcc.shopper-myaccount
- description: Shopper MyAccount Addresses scope READONLY
  flows:
  - authorizationCode
  scope: sfcc.shopper-myaccount.addresses
- description: Shopper MyAccount Addresses scope
  flows:
  - authorizationCode
  scope: sfcc.shopper-myaccount.addresses.rw
- description: Shopper MyAccount Baskets scope READONLY
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-myaccount.baskets
- description: Shopper MyAccount Orders scope READONLY
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-myaccount.orders
- description: Shopper MyAccount PaymentInstruments scope READONLY
  flows:
  - authorizationCode
  scope: sfcc.shopper-myaccount.paymentinstruments
- description: Shopper MyAccount PaymentInstruments scope
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-myaccount.paymentinstruments.rw
- description: Shopper MyAccount ProductLists scope READONLY
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-myaccount.productlists
- description: Shopper MyAccount ProductLists scope
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-myaccount.productlists.rw
- description: Shopper MyAccount scope
  flows:
  - authorizationCode
  scope: sfcc.shopper-myaccount.rw
- description: Allows read operations on shopper search.
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-product-search
- description: Shopper ProductLists scope READONLY
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-productlists
- description: scope granting read-access to product endpoints
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-products
- description: Allows read operations on shopper promotions
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-promotions
- description: Allows read operations on shopper seo.
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-seo
- description: standard aggregated scope granting read-access to a curated set of shopper endpoints
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-standard
- description: Allows read operations on shopper-stores
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.shopper-stores
- description: Trusted Agent External On Behalf Of scope
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.ta_ext_on_behalf_of
- description: Trusted System External On Behalf Of scope
  flows:
  - authorizationCode
  - clientCredentials
  scope: sfcc.ts_ext_on_behalf_of
slug: salesforce-commerce-cloud-scopes
source_filename: salesforce-commerce-cloud-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/salesforce-commerce-cloud-auth-api-openapi.yml, openapi/salesforce-commerce-cloud-campaigns-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-catalogs-api-openapi.yml, openapi/salesforce-commerce-cloud-coupons-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-customers-api-openapi.yml, openapi/salesforce-commerce-cloud-gift-certificates-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-orders-api-openapi.yml, openapi/salesforce-commerce-cloud-products-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-promotions-api-openapi.yml, openapi/salesforce-commerce-cloud-shopper-availability-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml, openapi/salesforce-commerce-cloud-shopper-consents-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-shopper-context-api-openapi.yml, openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-shopper-experience-api-openapi.yml,\
  \ openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-shopper-payments-api-openapi.yml, openapi/salesforce-commerce-cloud-shopper-products-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-shopper-promotions-api-openapi.yml, openapi/salesforce-commerce-cloud-shopper-search-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-shopper-seo-api-openapi.yml, openapi/salesforce-commerce-cloud-shopper-stores-api-openapi.yml,\n  openapi/salesforce-commerce-cloud-zones-api-openapi.yml\nschemes:\n- name: ShopperToken\n  source: openapi/salesforce-commerce-cloud-auth-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n\
  \  description: \"ShopperToken authentication follows the authorization code grant flow, as defined\\\n    \\ by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private),\\\n    \\ this authorization flow has further requirements. \\nFor a detailed description of the\\\n    \\ authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\\n\\\n    A shopper token allows you to access the Shopper API endpoints of both OCAPI and the B2C\\\n    \\ Commerce API. These endpoints can be used to build headless storefronts and other applications.\\n\\\n    The `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`.\\\n    \\ A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example)\\\n    \\ that cannot be accessed with a regular shopper token.\"\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-campaigns-api-openapi.yml\n\
  \  flows:\n  - flow: clientCredentials\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  - flow: authorizationCode\n    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-catalogs-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  - flow: authorizationCode\n    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-coupons-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n\
  \  - flow: authorizationCode\n    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-customers-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  - flow: authorizationCode\n    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-gift-certificates-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  - flow: authorizationCode\n    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n\
  \    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-orders-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  - flow: authorizationCode\n    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: ShopperTokenTsob\n  source: openapi/salesforce-commerce-cloud-orders-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/trusted-system/token\n  description: \"`ShopperTokenTsob` (TSOB = trusted system on behalf) is a child of the `ShopperToken`\\\n    \\ security scheme and extends\
  \ the functionality of `ShopperToken` for specific use cases.\\\n    \\ \\nA token of type `ShopperTokenTsob` allows you to access Shopper API endpoints, including\\\n    \\ OCAPI and B2C Commerce API for headless applications. \\nOther than endpoints that require\\\n    \\ this specific subtype, you can access all other endpoints secured by the `ShopperToken`\\\n    \\ parent scheme with a `ShopperTokenTsob`.\\nTo learn how to get a `ShopperTokenTsob` token,\\\n    \\ see [getTrustedSystemAccessToken](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:getTrustedSystemAccessToken).\"\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-products-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  - flow: authorizationCode\n    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n\
  \  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-promotions-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  - flow: authorizationCode\n    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: ShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-availability-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n\
  \  description: |-\n    ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements.\n    For a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n    A shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\n    The `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token.\n- name: ShopperClientContextToken\n  source: openapi/salesforce-commerce-cloud-shopper-availability-api-openapi.yml\n\
  \  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context\n  description: |-\n    ShopperClientContextToken is a separate security scheme used to track and validate client context information.\n    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.\n    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n    This token allows access to Shopper API endpoints for guest shoppers only.\n- name: ShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl:\
  \ https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  description: \"ShopperToken authentication follows the authorization code grant flow, as defined\\\n    \\ by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private),\\\n    \\ this authorization flow has further requirements. \\nFor a detailed description of the\\\n    \\ authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\\n\\\n    A shopper token allows you to access the Shopper API endpoints of both OCAPI and the B2C\\\n    \\ Commerce API. These endpoints can be used to build headless storefronts and other applications.\\n\\\n    The `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`.\\\
  \n    \\ A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example)\\\n    \\ that cannot be accessed with a regular shopper token.\"\n- name: RegisteredShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  description: |-\n    `RegisteredShopperToken` is a child of the `ShopperToken` security scheme and restricts access to a **registered (authenticated) shopper**. Access is only granted to a shopper token that represents a registered shopper; a guest shopper token is rejected.\n    Endpoints secured with `RegisteredShopperToken` operate on identity-bound resources of a registered shopper, such as their addresses,\
  \ payment instruments, password, or saved product lists. Besides these endpoints that require this specific subtype, all other endpoints secured by the `ShopperToken` parent scheme can be accessed with a `RegisteredShopperToken`.\n    To get a `RegisteredShopperToken`, the shopper must authenticate with SLAS (for example, through the authorization code flow or the [login endpoint](https://developer.salesforce.com/docs/commerce/commerce-api/references/auth?meta=authenticateCustomer)). For details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n- name: ShopperTokenTaob\n  source: openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/trusted-agent/token\n  description: \"`ShopperTokenTaob` (Taob = trusted agent on behalf) is a child of the `ShopperToken`\\\
  \n    \\ security scheme and extends the functionality of `ShopperToken` for specific use cases.\\\n    \\ \\nA token of type `ShopperTokenTaob` allows you to access Shopper API endpoints, including\\\n    \\ OCAPI and Salesforce Commerce API for headless applications. Besides endpoints that require\\\n    \\ this specific subtype, all other endpoints secured by the `ShopperToken` parent scheme\\\n    \\ can be accessed with a `ShopperTokenTaob`.\\nTo get a `ShopperTokenTaob` token, a `Taob`\\\n    \\ session needs to be created first (see [getTrustedAgentAuthorizationToken](https://developer.salesforce.com/docs/commerce/commerce-api/references/shopper-login?meta=getTrustedAgentAuthorizationToken)).\\\n    \\ \\nAfterwards the `ShopperTokenTaob` token can be gained (see [getTrustedAgentAccessToken](https://developer.salesforce.com/docs/commerce/commerce-api/references/shopper-login?meta=getTrustedAgentAccessToken)).\\n\\\n    For more information regarding the `Taob` flow see also [Trusted\
  \ Agent Authorization](https://developer.salesforce.com/docs/commerce/commerce-api/guide/slas-trusted-agent.html).\"\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  - flow: authorizationCode\n    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: ShopperClientContextToken\n  source: openapi/salesforce-commerce-cloud-shopper-baskets-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context\n  description: |-\n    ShopperClientContextToken is a separate security scheme used to track and validate client context information.\n\
  \    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.\n    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n    This token allows access to Shopper API endpoints for guest shoppers only.\n- name: ShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-consents-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  description: \"ShopperToken authentication follows the authorization\
  \ code grant flow, as defined\\\n    \\ by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private),\\\n    \\ this authorization flow has further requirements. \\nFor a detailed description of the\\\n    \\ authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\\n\\\n    A shopper token allows you to access the Shopper API endpoints B2C Commerce API. These endpoints\\\n    \\ can be used to build headless storefronts and other applications.\\nThe `ShopperToken`\\\n    \\ security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper\\\n    \\ API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that\\\n    \\ cannot be accessed with a regular shopper token.\"\n- name: ShopperClientContextToken\n  source: openapi/salesforce-commerce-cloud-shopper-consents-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n   \
  \ tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context\n  description: |-\n    ShopperClientContextToken is a separate security scheme used to track and validate client context information.\n    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.\n    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n    This token allows access to Shopper API endpoints for guest shoppers only.\n- name: ShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-context-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n\
  \    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  description: \"ShopperToken authentication follows the authorization code grant flow, as defined\\\n    \\ by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private),\\\n    \\ this authorization flow has further requirements. \\nFor a detailed description of the\\\n    \\ authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\\n\\\n    A shopper token allows you to access the Shopper API endpoints of both the Open Commerce\\\n    \\ API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts\\\n    \\ and other applications.\\nThe `ShopperToken` security scheme is a parent of other security\\\n    \\ schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child\\\n    \\ scheme (`ShopperTokenTsob`,\
  \ for example) that cannot be accessed with a regular shopper\\\n    \\ token.\"\n- name: ShopperClientContextToken\n  source: openapi/salesforce-commerce-cloud-shopper-context-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context\n  description: |-\n    ShopperClientContextToken is a separate security scheme used to track and validate client context information.\n    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.\n    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n    This token allows access to Shopper API endpoints for guest shoppers only.\n- name: ShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml\n  flows:\n  -\
  \ flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  description: \"ShopperToken authentication follows the authorization code grant flow, as defined\\\n    \\ by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private),\\\n    \\ this authorization flow has further requirements. \\nFor a detailed description of the\\\n    \\ authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\\n\\\n    A shopper token allows you to access the Shopper API endpoints of both the Open Commerce\\\n\
  \    \\ API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts\\\n    \\ and other applications.\\nThe `ShopperToken` security scheme is a parent of other security\\\n    \\ schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child\\\n    \\ scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper\\\n    \\ token.\"\n- name: RegisteredShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  description: |-\n    `RegisteredShopperToken` is a child of the `ShopperToken` security scheme and restricts access to a **registered (authenticated) shopper**.\
  \ Access is only granted to a shopper token that represents a registered shopper; a guest shopper token is rejected.\n    Endpoints secured with `RegisteredShopperToken` operate on identity-bound resources of a registered shopper, such as their addresses, payment instruments, password, or saved product lists. Besides these endpoints that require this specific subtype, all other endpoints secured by the `ShopperToken` parent scheme can be accessed with a `RegisteredShopperToken`.\n    To get a `RegisteredShopperToken`, the shopper must authenticate with SLAS (for example, through the authorization code flow or the [login endpoint](https://developer.salesforce.com/docs/commerce/commerce-api/references/auth?meta=authenticateCustomer)). For details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n\
  \    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  - flow: authorizationCode\n    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: ShopperClientContextToken\n  source: openapi/salesforce-commerce-cloud-shopper-customers-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context\n  description: |-\n    ShopperClientContextToken is a separate security scheme used to track and validate client context information.\n    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.\n    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n\
  \    This token allows access to Shopper API endpoints for guest shoppers only.\n- name: ShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-experience-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  description: |-\n    ShopperToken authentication follows the authorization code grant flow, as defined by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private), this authorization flow has further requirements.\n    For a detailed description of the authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n\
  \    A shopper token allows you to access the Shopper API endpoints of both the Open Commerce API (OCAPI) and the B2C Commerce API. These endpoints can be used to build headless storefronts and other applications.\n    The `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`. A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example) that cannot be accessed with a regular shopper token.\n- name: ShopperClientContextToken\n  source: openapi/salesforce-commerce-cloud-shopper-experience-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context\n  description: |-\n    ShopperClientContextToken is a separate security scheme used to track and validate client context information.\n    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers,\
  \ use existing ShopperToken flows.\n    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n    This token allows access to Shopper API endpoints for guest shoppers only.\n- name: ShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  description: \"ShopperToken authentication follows the authorization code grant flow, as defined\\\n    \\ by the OAuth 2.1 standard. Depending on the type of OAuth\
  \ client (public or private),\\\n    \\ this authorization flow has further requirements. \\nFor a detailed description of the\\\n    \\ authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\\n\\\n    A shopper token allows you to access the Shopper API endpoints of both OCAPI and the B2C\\\n    \\ Commerce API. These endpoints can be used to build headless storefronts and other applications.\\n\\\n    The `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`.\\\n    \\ A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example)\\\n    \\ that cannot be accessed with a regular shopper token.\"\n- name: ShopperTokenTsob\n  source: openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/trusted-system/token\n\
  \  description: \"`ShopperTokenTsob` (Tsob = trusted system on behalf) is a child of the `ShopperToken`\\\n    \\ security scheme and extends the functionality of `ShopperToken` for specific use cases.\\\n    \\ \\nA token of type `ShopperTokenTsob` allows you to access Shopper API endpoints, including\\\n    \\ OCAPI and Salesforce Commerce API for headless applications. \\nBesides endpoints that\\\n    \\ require this specific subtype, all other endpoints secured by the `ShopperToken` parent\\\n    \\ scheme can be accessed with a `ShopperTokenTsob`.\\nTo learn how to get a `ShopperTokenTsob`\\\n    \\ token, see [getTrustedSystemAccessToken](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:getTrustedSystemAccessToken).\"\n- name: AmOAuth2\n  source: openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  - flow: authorizationCode\n\
  \    authorizationUrl: https://account.demandware.com/dwsso/oauth2/authorize\n    tokenUrl: https://account.demandware.com/dwsso/oauth2/access_token\n  description: AccountManager OAuth 2.0 bearer token Authentication.\n- name: ShopperClientContextToken\n  source: openapi/salesforce-commerce-cloud-shopper-orders-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context\n  description: |-\n    ShopperClientContextToken is a separate security scheme used to track and validate client context information.\n    It is valid for Guest shoppers flows only using SLAS private clients. For registered shoppers, use existing ShopperToken flows.\n    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n    This token allows access to Shopper API endpoints for\
  \ guest shoppers only.\n- name: ShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-payments-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  - flow: authorizationCode\n    authorizationUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/authorize\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n  description: \"ShopperToken authentication follows the authorization code grant flow, as defined\\\n    \\ by the OAuth 2.1 standard. Depending on the type of OAuth client (public or private),\\\n    \\ this authorization flow has further requirements. \\nFor a detailed description of the\\\n    \\ authorization flow, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\\\
  n\\\n    A shopper token allows you to access the Shopper API endpoints of both OCAPI and the B2C\\\n    \\ Commerce API. These endpoints can be used to build headless storefronts and other applications.\\n\\\n    The `ShopperToken` security scheme is a parent of other security schemes, such as `ShopperTokenTsob`.\\\n    \\ A Shopper API endpoint can require a specific child scheme (`ShopperTokenTsob`, for example)\\\n    \\ that cannot be accessed with a regular shopper token.\"\n- name: ShopperClientContextToken\n  source: openapi/salesforce-commerce-cloud-shopper-payments-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context\n  description: |-\n    ShopperClientContextToken is a separate security scheme used to track and validate client context information.\n    It is valid for Guest shoppers flows only using SLAS private clients. For registered\
  \ shoppers, use existing ShopperToken flows.\n    For authentication details, see the [SLAS overview](https://developer.salesforce.com/docs/commerce/commerce-api/references?meta=shopper-login:Summary).\n    This token allows access to Shopper API endpoints for guest shoppers only.\n- name: ShopperToken\n  source: openapi/salesforce-commerce-cloud-shopper-products-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token\n\n\n# --- truncated at 32 KB (55 KB total) ---\n# Full source: https://artifacts.apis.io/salesforce-commerce-cloud/scopes/salesforce-commerce-cloud-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/salesforce-commerce-cloud/scopes/salesforce-commerce-cloud-scopes.yml
summary_line: 52 scopes · clientCredentials/authorizationCode
tags:
- Commerce
- E-Commerce
- Headless Commerce
- Salesforce
- B2C Commerce
- B2B Commerce
- Demandware
token_bound: false
token_urls:
- https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token
- https://account.demandware.com/dwsso/oauth2/access_token
- https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/trusted-system/token
- https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/token?hint=client_context
- https://{shortCode}.api.commercecloud.salesforce.com/shopper/auth/v1/organizations/{organizationId}/oauth2/trusted-agent/token
---
