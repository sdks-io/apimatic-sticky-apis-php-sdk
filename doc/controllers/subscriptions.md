# Subscriptions

Below you will find methods related to Subscriptions

```php
$subscriptionsController = $client->getSubscriptionsController();
```

## Class Name

`SubscriptionsController`

## Methods

* [Bill Subscription Now](../../doc/controllers/subscriptions.md#bill-subscription-now)
* [Update Recurring Date](../../doc/controllers/subscriptions.md#update-recurring-date)
* [Update Offer](../../doc/controllers/subscriptions.md#update-offer)
* [Force Next Gateway by Order I Ds](../../doc/controllers/subscriptions.md#force-next-gateway-by-order-i-ds)
* [Get Subscription](../../doc/controllers/subscriptions.md#get-subscription)
* [Get Subsciptions with Filter](../../doc/controllers/subscriptions.md#get-subsciptions-with-filter)
* [Get Subsciption History](../../doc/controllers/subscriptions.md#get-subsciption-history)


# Bill Subscription Now

```php
function billSubscriptionNow(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BillSubscriptionNowDecline`](../../doc/models/bill-subscription-now-decline.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$subscriptionsController = $client->getSubscriptionsController();
$apiResponse = $subscriptionsController->billSubscriptionNow(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BillSubscriptionNowDecline:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "status": "SUCCESS",
  "data": {
    "errorFound": 1,
    "declineReason": "Force Bill ERROR =>: This transaction has been declined",
    "responseCode": 800,
    "responseMessage": "Force Bill ERROR =>: This transaction has been declined",
    "orderId": 10182
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found | [`BillSubscriptionNowInvalidIdException`](../../doc/models/bill-subscription-now-invalid-id-exception.md) |


# Update Recurring Date

```php
function updateRecurringDate(
    UpdateRecurringDateRequest $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateRecurringDateRequest`](../../doc/models/update-recurring-date-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateRecurringDateSuccess`](../../doc/models/update-recurring-date-success.md).

## Example Usage

```php
$body = UpdateRecurringDateRequestBuilder::init(
    '2019-10-10'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$subscriptionsController = $client->getSubscriptionsController();
$apiResponse = $subscriptionsController->updateRecurringDate(
    $body,
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateRecurringDateSuccess:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "status": "SUCCESS"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found | [`UpdateRecurringDateInvalidSubscriptionIdException`](../../doc/models/update-recurring-date-invalid-subscription-id-exception.md) |
| 422 | Unprocessable Entity | [`UpdateRecurringDateInvalidFormatException`](../../doc/models/update-recurring-date-invalid-format-exception.md) |


# Update Offer

```php
function updateOffer(
    UpdateOfferRequest $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateOfferRequest`](../../doc/models/update-offer-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateOfferStandard`](../../doc/models/update-offer-standard.md).

## Example Usage

```php
$body = UpdateOfferRequestBuilder::init(
    1,
    2
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$subscriptionsController = $client->getSubscriptionsController();
$apiResponse = $subscriptionsController->updateOffer(
    $body,
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateOfferStandard:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "status": "SUCCESS"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 422 | Unprocessable Entity | [`UpdateOfferProductNotOnOfferException`](../../doc/models/update-offer-product-not-on-offer-exception.md) |


# Force Next Gateway by Order I Ds

Force the next gateway for subscriptions tied to specified order IDs. `keys` is an array of Order IDs.

```php
function forceNextGatewayByOrderIDs(
    ForceNextGatewayByOrderIDsRequest $body,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ForceNextGatewayByOrderIDsRequest`](../../doc/models/force-next-gateway-by-order-i-ds-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ForceNextGatewayByOrderIDs`](../../doc/models/force-next-gateway-by-order-i-ds.md).

## Example Usage

```php
$body = ForceNextGatewayByOrderIDsRequestBuilder::init(
    'order',
    132,
    1,
    [
        29500,
        29501
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionsController = $client->getSubscriptionsController();
$apiResponse = $subscriptionsController->forceNextGatewayByOrderIDs(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ForceNextGatewayByOrderIDs:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "status": "SUCCESS"
}
```


# Get Subscription

Gets the subscription for the given ID.

**Response Data**  
Response parameters expected in object contained within the `data` field **object**:

| Field | Data Type | Description |
| --- | --- | --- |
| id | String | The Subscription ID. |
| contact_id | Integer | The Subscription contact ID. |
| created_at | String | The Subscription date timestamp. |
| is_recurring | Boolean | True if the Subscription is recurring. |
| recur_at | String | The Subscription recurring date. |
| forecasted_revenue | Numeric | The Subscription forecasted revenue. |
| credit | Numeric | The Subscription credit. |
| ith variants. |  |  |
| product | Object | The Subscription product. |
| product.id | Integer | The Subscription product ID. |
| product.variant_id | Integer | The Subscription product variant ID. |
| product.name | Integer | The Subscription product name. |
| product.quantity | Integer | The Subscription product quantity. |
| product.children | Array | The Subscription product children. |
| product.children.\*.id | Integer | The Subscription product children ID. |
| product.children.\*.variant_id | Integer | The Subscription product children variant ID. |
| product.children.\*.name | Integer | The Subscription product children name. |
| product.children.\*.quantity | Integer | The Subscription product children quantity. |
| next_product | Object | The Subscription product. |
| next_product.id | Integer | The Subscription next product ID. |
| next_product.variant_id | Integer | The Subscription next product variant ID. |
| next_product.name | Integer | The Subscription next product name. |
| next_product.quantity | Integer | The Subscription next product quantity. |
| next_product.children | Array | The Subscription next product children. |
| next_product.children.\*.id | Integer | The Subscription next product children ID. |
| next_product.children.\*.variant_id | Integer | The Subscription next product children variant ID. |
| next_product.children.\*.name | Integer | The Subscription next product children name. |
| next_product.children.\*.quantity | Integer | The Subscription next product children quantity. |
| shipping | Object | Object containing Subscription shipping details. |
| shipping.first_name | String | The Subscription subject shipping first name. |
| shipping.last_name | String | The Subscription subject shipping last name. |
| shipping.address | String | The Subscription subject shipping address. |
| shipping.address2 | String | The Subscription subject shipping alternative address. |
| shipping.city | String | The Subscription subject shipping city. |
| shipping.state | String | The Subscription subject shipping state. |
| shipping.zip | String | The Subscription subject shipping city zip code. |
| shipping.country | String | The Subscription subject country. |
| shipping.country2 | String | The Subscription subject shipping city ISO code. |
| discounts | Object | Object containing Subscription discount details. |
| discounts.flat_amount | Numeric | The flat amount of the discount. |
| discounts.percent | Numeric | The percent amount of the discount. |
| discounts.prepaid | Numeric | The prepaid amount of the discount. |
| status | String | There are 4 types of subscription statuses:  <br>\- active  <br>\- paused  <br>\- retrying  <br>\- cancelled |
| billing_model.id | Integer | The billing model ID. |
| billing_model.name | String | The billing model name. |
| billing_model.expire_cycles | Integer | The number of cycles until billing model expires. |
| billing_model.created_at | Object | Contains details of when the billing model was created. |
| billing_model.created_at.\*.date | String | A timestamp when the billing model was created. |
| billing_model.created_at.\*.timezone_type | Integer | The timezone type number where the billing model was created. |
| billing_model.created_at.\*.timezone | String | The name of the timezone where the billing model was created. |
| billing_model.updated_at | Object | Contains details of when the billing model was created |
| billing_model.updated_at .\*.date | String | A timestamp when the billing model was updated. |
| billing_model.updated_at.\*.timezone_type | Integer | The timezone type number where the billing model was updated. |
| billing_model.updated_at.\*.timezone | String | The name of the timezone where the billing model was updated. |
| billing_model.is_archived | Integer Flag | The billing model archived status. |
| billing_model.is_preserve_quantity | Integer Flag | The billing model status to preserve initial order quantity. |
| billing_model.is_default | Integer Flag | The billing model default status. |
| billing_model.week | Integer | A number between 1 and 5 that represents the week in a month of next billing period. |
| billing_model.day | Integer | A number between 1 and 7 that represents the day of the week of next billing period. |
| billing_model.days | Integer | The number of days between the next billing period. |
| billing_model.date | Integer | The billing date of the month.A number between 1 and 31. |
| billing_model.dates | Array | A list of bill frequency dates |
| billing_model.description | String | A description of the billing model. |
| billing_model.type | Object | Contains details about billing model type |
| billing_model.type.\*.id | Integer | The billing model type ID. |
| billing_model.type.\*.name | String | The billing model type name. |
| billing_model.frequency | Integer | The number of billing periods within the frequency type. |
| billing_model.frequency_type_id | Integer | A number that represents the frequency type. Either monthly or yearly. |
| billing_model.cut_off_day | Integer | The frequency type id. Alias to buffer_days |
| billing_model.creator | Object | Contains details of the billing model creator. |
| billing_model.creator.\*.department_id | Integer | The department ID assigned to the billing model creator. |
| billing_model.creator.\*.is_active | Integer Flag | The billing model creator active status. |
| billing_model.creator.\*.name | String | The billing model creator name. |
| billing_model.creator.\*.email | String | The billing model creator email address. |
| billing_model.creator.\*.call_center_provider_id | Integer | The call center provided ID who created the billing model. |
| billing_model.updator | Object | Contains details of the billing model updator |
| billing_model.updator.\*.department_id | Integer | The department ID assigned to the billing model updator. |
| billing_model.updator.\*.is_active | Integer Flag | The billing model updator active status. |
| billing_model.updator.\*.name | String | The billing model updator name. |
| billing_model.updator.\*.email | String | The billing model updator email address. |
| billing_model.updator.\*.call_center_provider_id | Integer | The call center provided ID who updated the billing model. |
| stop_after_next_rebill | Boolean | True if the order that have been set to stop recurring after next successful rebill. |

```php
function getSubscription(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetSubscription`](../../doc/models/get-subscription.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$subscriptionsController = $client->getSubscriptionsController();
$apiResponse = $subscriptionsController->getSubscription(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetSubscription:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "status": "SUCCESS",
  "data": {
    "id": "b98daa0331cf5c5857fffd2324041988",
    "created_at": "2020-01-06 14:28:26",
    "is_recurring": 0,
    "recur_at": "2020-01-13",
    "depth": 1,
    "forecasted_revenue": "99.99",
    "credit": "0.00",
    "product": {
      "id": 22,
      "variant_id": 0,
      "name": "Consent Product",
      "quantity": 1,
      "children": []
    },
    "next_product": {
      "id": 22,
      "name": "Consent Product",
      "quantity": 1,
      "children": []
    },
    "shipping": {
      "first_name": "Wade",
      "last_name": "Test",
      "address": "123 Main St",
      "address2": "",
      "city": "Tampa",
      "state": "FL",
      "zip": "33607",
      "country": "United States",
      "country_iso2": "US"
    },
    "discounts": {
      "flat_amount": "0.00",
      "percent": 0,
      "prepaid": "0.00"
    },
    "status": "cancelled",
    "billing_model": {
      "id": 3,
      "name": "Every 7 Days",
      "expire_cycles": 0,
      "buffer_days": 0,
      "created_at": {
        "date": "2019-04-29 15:14:41.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "updated_at": {
        "date": "2019-05-14 14:30:09.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "is_archived": 0,
      "is_preserve_quantity": 1,
      "is_default": null,
      "week": 0,
      "day": 0,
      "days": 7,
      "date": 7,
      "dates": [],
      "description": "Bills every 7 days",
      "type": {
        "id": 1,
        "name": "Bill by cycle"
      },
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Primary Admin",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0
      },
      "updator": {
        "department_id": 0,
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com",
        "call_center_provider_id": 0
      }
    }
  }
}
```


# Get Subsciptions with Filter

This function allows to list subscriptions based on the `filter` passed in the URL.
`filter` possible values: `order`, `email`.
If `filter` is `email` then the parameter `value` in the request should be an email address, if it is `order` then `value` should be an order id.

```php
function getSubsciptionsWithFilter(string $value, string $domain, string $v2Ext, string $filter): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `value` | `string` | Query, Required | A email address you wish to filter |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `filter` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetSubsciption`](../../doc/models/get-subsciption.md).

## Example Usage

```php
$value = 'test@email.com';

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$filter = 'filter4';

$subscriptionsController = $client->getSubscriptionsController();
$apiResponse = $subscriptionsController->getSubsciptionsWithFilter(
    $value,
    $domain,
    $v2Ext,
    $filter
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetSubsciption:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "status": "SUCCESS",
  "data": {
    "id": "b98daa0331cf5c5857fffd2324041988",
    "created_at": "2020-01-06 14:28:26",
    "is_recurring": 0,
    "recur_at": "2020-01-13",
    "depth": 1,
    "forecasted_revenue": "99.99",
    "credit": "0.00",
    "product": {
      "id": 22,
      "variant_id": 0,
      "name": "Consent Product",
      "quantity": 1,
      "children": []
    },
    "next_product": {
      "id": 22,
      "name": "Consent Product",
      "quantity": 1,
      "children": []
    },
    "shipping": {
      "first_name": "Wade",
      "last_name": "Test",
      "address": "123 Main St",
      "address2": "",
      "city": "Tampa",
      "state": "FL",
      "zip": "33607",
      "country": "United States",
      "country_iso2": "US"
    },
    "discounts": {
      "flat_amount": "0.00",
      "percent": 0,
      "prepaid": "0.00"
    },
    "status": "cancelled",
    "billing_model": {
      "id": 3,
      "name": "Every 7 Days",
      "expire_cycles": 0,
      "buffer_days": 0,
      "created_at": {
        "date": "2019-04-29 15:14:41.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "updated_at": {
        "date": "2019-05-14 14:30:09.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "is_archived": 0,
      "is_preserve_quantity": 1,
      "is_default": null,
      "week": 0,
      "day": 0,
      "days": 7,
      "date": 7,
      "dates": [],
      "description": "Bills every 7 days",
      "type": {
        "id": 1,
        "name": "Bill by cycle"
      },
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Primary Admin",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0
      },
      "updator": {
        "department_id": 0,
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com",
        "call_center_provider_id": 0
      }
    }
  }
}
```


# Get Subsciption History

Returns all orders in the history (order chain) of the given Subscription ID.

When a single transaction is made with more than one subscription product the first product is created as an 'Order' model and all subsequent products in that order are created as 'Upsell' models.

Upsells are included in this response along with their main order data in the 'main' key.

```php
function getSubsciptionHistory(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$subscriptionsController = $client->getSubscriptionsController();
$apiResponse = $subscriptionsController->getSubsciptionHistory(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

