# Product Review Resource

::: warning This is an API2 (Merchant API) resource
The Product Review endpoints work differently from the other API resources:

- **Host and prefix:** the requests must be sent to the API2 host with the `/merchant-api` prefix:
  `https://shopname.api2.myshoprenter.hu/merchant-api/...`
- **Authentication:** only OAuth access tokens are accepted (`Authorization: Bearer <token>`), Basic Auth is not supported.
  See [Acquiring an Access Token](../development/api/12_acquiring_an_access_token.md).
- **Identifiers:** the endpoints use the inner (integer) identifiers instead of the base64 encoded ids.
  The inner identifier of a product can be found in the `innerId` field of the [Product Resource](./product.md).
- **Format:** the requests and responses are always JSON, XML is not supported.
- The `full`, `outerId`, [batch](../development/api/04_batch.md) and other features of the legacy API are not available.
:::

The reviews of a product can also be reached through the `productReviews` link of the [Product Resource](./product.md).

## Properties

<ResourceProperties :resource="'product_review'" :lang="'en'"/>

<ResourceScopes :resource="'product_review'"/>

## Endpoints

### Reviews of a product

[//]: <> (GETCOLLECTION ENDPOINT)
<ResourceEndpoint :resource="'product_review'" :endpoint="'getCollection'" :lang="'en'">

<template v-slot:responseJSON>

<<< @/docs/fixtures/api/product_review/response/json/get_page.json

</template>

</ResourceEndpoint>

[//]: <> (GET ENDPOINT)
<ResourceEndpoint :resource="'product_review'" :endpoint="'get'" :lang="'en'">

<template v-slot:responseJSON>

<<< @/docs/fixtures/api/product_review/response/json/get_id.json

</template>

</ResourceEndpoint>

[//]: <> (POST ENDPOINT)
<ResourceEndpoint :resource="'product_review'" :endpoint="'post'" :lang="'en'">

<template v-slot:request>

<<< @/docs/fixtures/api/product_review/request/post.json

</template>

<template v-slot:responseJSON>

<<< @/docs/fixtures/api/product_review/response/json/post.json

</template>

</ResourceEndpoint>

[//]: <> (PUT ENDPOINT)
<ResourceEndpoint :resource="'product_review'" :endpoint="'put'" :lang="'en'">

<template v-slot:request>

<<< @/docs/fixtures/api/product_review/request/put.json

</template>

<template v-slot:responseJSON>

<<< @/docs/fixtures/api/product_review/response/json/get_id.json

</template>

</ResourceEndpoint>

[//]: <> (DELETE ENDPOINT)
<ResourceEndpoint :resource="'product_review'" :endpoint="'delete'" :lang="'en'"/>

### Reviews of the shop

[//]: <> (GETCOLLECTION SHOP-WIDE ENDPOINT)
<ResourceEndpoint :resource="'product_review'" :endpoint="'getCollectionShopWide'" :lang="'en'">

<template v-slot:responseJSON>

<<< @/docs/fixtures/api/product_review/response/json/get_page.json

</template>

</ResourceEndpoint>

[//]: <> (GET SHOP-WIDE ENDPOINT)
<ResourceEndpoint :resource="'product_review'" :endpoint="'getShopWide'" :lang="'en'">

<template v-slot:responseJSON>

<<< @/docs/fixtures/api/product_review/response/json/get_id.json

</template>

</ResourceEndpoint>

## Errors

In case of an error the response contains a human-readable message (`error`) and a machine-readable code (`errorCode`):

<<< @/docs/fixtures/api/product_review/response/json/error.json

| Status code | Error code | Description |
| --- | --- | --- |
| 400 | `malformed_request_body` | The request body is not a valid JSON object. |
| 400 | `missing_required_field` | A required field (`author`, `text`, `rating`) is missing. |
| 400 | `invalid_field_value` | A field has an invalid type or format. |
| 400 | `invalid_filter_value` | A search parameter (`page`, `limit`, `status`, dates, etc.) has an invalid value. |
| 400 | `invalid_customer_id` | There is no customer with the given `customerId`. |
| 400 | `author_too_short`, `author_too_long`, `author_invalid_characters` | The `author` field is invalid. |
| 400 | `text_too_long`, `text_invalid_characters` | The `text` field is invalid. |
| 400 | `rating_out_of_range` | The `rating` is not between 0 and 5. |
| 400 | `status_unsupported` | The `status` (field or filter) is not 0 or 1. |
| 401 | `unauthorized` | The access token is missing, invalid or expired. |
| 403 | `forbidden` | The access token does not have the required scope. |
| 404 | `product_not_found` | There is no product with the given identifier. |
| 404 | `product_review_not_found` | There is no review with the given identifier (under the given product). |
| 404 | `not_found` | Unknown Merchant API path (e.g. `/merchant-api/products/abc/reviews`). |
| 500 | `internal_error` | An unexpected error occurred. |
