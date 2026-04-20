# Credits

```php
$creditsController = $client->getCreditsController();
```

## Class Name

`CreditsController`

## Methods

* [Create Update Subscription Credit](../../doc/controllers/credits.md#create-update-subscription-credit)
* [Delete Subscription Credit](../../doc/controllers/credits.md#delete-subscription-credit)
* [Get Subscription Credit](../../doc/controllers/credits.md#get-subscription-credit)
* [Issue Subscription Credit](../../doc/controllers/credits.md#issue-subscription-credit)
* [Destroy Subscription Credit](../../doc/controllers/credits.md#destroy-subscription-credit)


# Create Update Subscription Credit

This will be used to either create or update a subscription credit.

`action` is an additional parameter that can be passed in the request. when the `action` is `replace` the amount that is passed in the request will be the amount that is now a credit on the subscription. If it is not passed, and there is already a credit on the subscription, the amount passed will be ADDED to the subscription

```php
function createUpdateSubscriptionCredit(
    CreateUpdateSubscriptionCreditRequest $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateUpdateSubscriptionCreditRequest`](../../doc/models/create-update-subscription-credit-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ReplaceSubscriptionCredit`](../../doc/models/replace-subscription-credit.md).

## Example Usage

```php
$body = CreateUpdateSubscriptionCreditRequestBuilder::init(
    '100',
    'replace'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$creditsController = $client->getCreditsController();
$apiResponse = $creditsController->createUpdateSubscriptionCredit(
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
    echo 'ReplaceSubscriptionCredit:';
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
    "item_id": "66df563e89dfb6dd5b58be77db025158",
    "amount": "100",
    "created_at": "2019-10-07 13:54:37",
    "updated_at": "2019-10-08 07:19:51",
    "type": {
      "id": 1,
      "name": "Susbcription"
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
      "department_id": 3,
      "id": 2,
      "is_active": 1,
      "name": "Primary Admin",
      "email": "developers@limelightcrm.com",
      "call_center_provider_id": 0
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found | [`InvalidSubscriptionIdException`](../../doc/models/invalid-subscription-id-exception.md) |


# Delete Subscription Credit

Remove a subscription credit

```php
function deleteSubscriptionCredit(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteSubscriptionCredit`](../../doc/models/delete-subscription-credit.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$creditsController = $client->getCreditsController();
$apiResponse = $creditsController->deleteSubscriptionCredit(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteSubscriptionCredit:';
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
| 404 | Not Found | [`InvalidSubscripitionIdException`](../../doc/models/invalid-subscripition-id-exception.md) |


# Get Subscription Credit

View the details of a subscription credit

```php
function getSubscriptionCredit(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetSubscriptionCredit`](../../doc/models/get-subscription-credit.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$creditsController = $client->getCreditsController();
$apiResponse = $creditsController->getSubscriptionCredit(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetSubscriptionCredit:';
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
    "item_id": "66df563e89dfb6dd5b58be77db025158",
    "amount": "225.0000",
    "created_at": "2019-10-07 13:54:37",
    "updated_at": "2019-10-08 07:22:23",
    "type": {
      "id": 1,
      "name": "Susbcription"
    },
    "creator": {
      "department_id": 0,
      "id": 999999,
      "is_active": 1,
      "name": "Lime Light CRM",
      "email": "admin@limelightcrm.com",
      "call_center_provider_id": 0
    },
    "updator": {
      "department_id": 3,
      "id": 2,
      "is_active": 1,
      "name": "Primary Admin",
      "email": "developers@limelightcrm.com",
      "call_center_provider_id": 0
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found | [`InvalidSubscriptionIdException`](../../doc/models/invalid-subscription-id-exception.md) |


# Issue Subscription Credit

Adds or replace credit to an order.
credit_action parameter is optional. If passed and equals 'replace' the credit gets replaced, else the credit gets added to the existing credit.

```php
function issueSubscriptionCredit(
    IssueSubscriptionCreditRequest $body,
    string $domain,
    string $v2Ext,
    string $orderId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`IssueSubscriptionCreditRequest`](../../doc/models/issue-subscription-credit-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `orderId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = IssueSubscriptionCreditRequestBuilder::init(
    15,
    'replace'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$orderId = 'order_id6';

$creditsController = $client->getCreditsController();
$apiResponse = $creditsController->issueSubscriptionCredit(
    $body,
    $domain,
    $v2Ext,
    $orderId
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


# Destroy Subscription Credit

Remove credit of an order.

```php
function destroySubscriptionCredit(string $domain, string $v2Ext, string $orderId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `orderId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$orderId = 'order_id6';

$creditsController = $client->getCreditsController();
$apiResponse = $creditsController->destroySubscriptionCredit(
    $domain,
    $v2Ext,
    $orderId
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

