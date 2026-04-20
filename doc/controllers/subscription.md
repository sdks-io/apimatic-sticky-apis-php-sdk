# Subscription

```php
$subscriptionController = $client->getSubscriptionController();
```

## Class Name

`SubscriptionController`

## Methods

* [Get Subscription](../../doc/controllers/subscription.md#get-subscription)
* [Get Next Shipment Positions](../../doc/controllers/subscription.md#get-next-shipment-positions)
* [Stop Subscription](../../doc/controllers/subscription.md#stop-subscription)
* [Resume Subscription](../../doc/controllers/subscription.md#resume-subscription)
* [Skip Next Shipment Positions](../../doc/controllers/subscription.md#skip-next-shipment-positions)
* [Get Parent Subscription](../../doc/controllers/subscription.md#get-parent-subscription)
* [Get Child Subscription](../../doc/controllers/subscription.md#get-child-subscription)
* [Reschedule Subscription](../../doc/controllers/subscription.md#reschedule-subscription)
* [Update Subscription](../../doc/controllers/subscription.md#update-subscription)
* [Update Subscription Frequency](../../doc/controllers/subscription.md#update-subscription-frequency)


# Get Subscription

```php
function getSubscription(string $domain, string $v3Ext, string $newSubId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `newSubId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetSubscriptionGetSubscription`](../../doc/models/get-subscription-get-subscription.md).

## Example Usage

```php
$domain = 'domain6';

$v3Ext = 'v3_ext6';

$newSubId = 'new_sub_id2';

$subscriptionController = $client->getSubscriptionController();
$apiResponse = $subscriptionController->getSubscription(
    $domain,
    $v3Ext,
    $newSubId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetSubscriptionGetSubscription:';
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
    "id": 149,
    "contact_id": 168,
    "offer_type_id": 5,
    "created_at": "2022-11-22T17:19:31.000000Z",
    "updated_at": "2023-02-14T11:53:47.000000Z",
    "deleted_at": null,
    "offer_id": 16,
    "billing_model_id": 3,
    "is_completed": true,
    "is_active": false,
    "is_child": false
  }
}
```


# Get Next Shipment Positions

```php
function getNextShipmentPositions(string $domain, string $v3Ext, string $newSubId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `newSubId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetNextShipmentPositions`](../../doc/models/get-next-shipment-positions.md).

## Example Usage

```php
$domain = 'domain6';

$v3Ext = 'v3_ext6';

$newSubId = 'new_sub_id2';

$subscriptionController = $client->getSubscriptionController();
$apiResponse = $subscriptionController->getNextShipmentPositions(
    $domain,
    $v3Ext,
    $newSubId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetNextShipmentPositions:';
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


# Stop Subscription

```php
function stopSubscription(string $domain, string $v3Ext, string $newSubId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `newSubId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`StopSubscription`](../../doc/models/stop-subscription.md).

## Example Usage

```php
$domain = 'domain6';

$v3Ext = 'v3_ext6';

$newSubId = 'new_sub_id2';

$subscriptionController = $client->getSubscriptionController();
$apiResponse = $subscriptionController->stopSubscription(
    $domain,
    $v3Ext,
    $newSubId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'StopSubscription:';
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
| 404 | Not Found | [`StopSubscriptionStopSubscriptionException`](../../doc/models/stop-subscription-stop-subscription-exception.md) |


# Resume Subscription

```php
function resumeSubscription(string $domain, string $v3Ext, string $newSubId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `newSubId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ResumeSubscription`](../../doc/models/resume-subscription.md).

## Example Usage

```php
$domain = 'domain6';

$v3Ext = 'v3_ext6';

$newSubId = 'new_sub_id2';

$subscriptionController = $client->getSubscriptionController();
$apiResponse = $subscriptionController->resumeSubscription(
    $domain,
    $v3Ext,
    $newSubId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ResumeSubscription:';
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


# Skip Next Shipment Positions

```php
function skipNextShipmentPositions(string $domain, string $v3Ext, string $newSubId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `newSubId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SkipNextShipmentPositions`](../../doc/models/skip-next-shipment-positions.md).

## Example Usage

```php
$domain = 'domain6';

$v3Ext = 'v3_ext6';

$newSubId = 'new_sub_id2';

$subscriptionController = $client->getSubscriptionController();
$apiResponse = $subscriptionController->skipNextShipmentPositions(
    $domain,
    $v3Ext,
    $newSubId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SkipNextShipmentPositions:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Parent Subscription

```php
function getParentSubscription(string $domain, string $v3Ext, string $newSubId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `newSubId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetParentSubscription`](../../doc/models/get-parent-subscription.md).

## Example Usage

```php
$domain = 'domain6';

$v3Ext = 'v3_ext6';

$newSubId = 'new_sub_id2';

$subscriptionController = $client->getSubscriptionController();
$apiResponse = $subscriptionController->getParentSubscription(
    $domain,
    $v3Ext,
    $newSubId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetParentSubscription:';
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
    "id": 237,
    "contact_id": 181,
    "offer_type_id": 5,
    "created_at": "2023-03-20T16:38:28.000000Z",
    "updated_at": "2023-03-20T16:38:28.000000Z",
    "deleted_at": null,
    "offer_id": 16,
    "billing_model_id": 4,
    "is_completed": false,
    "is_active": true,
    "laravel_through_key": 238,
    "is_child": false
  }
}
```


# Get Child Subscription

```php
function getChildSubscription(string $domain, string $v3Ext, string $newSubId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `newSubId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetChildSubscription`](../../doc/models/get-child-subscription.md).

## Example Usage

```php
$domain = 'domain6';

$v3Ext = 'v3_ext6';

$newSubId = 'new_sub_id2';

$subscriptionController = $client->getSubscriptionController();
$apiResponse = $subscriptionController->getChildSubscription(
    $domain,
    $v3Ext,
    $newSubId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetChildSubscription:';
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
    "id": 238,
    "contact_id": 181,
    "offer_type_id": 5,
    "created_at": "2023-03-20T16:38:29.000000Z",
    "updated_at": "2023-03-20T16:38:29.000000Z",
    "deleted_at": null,
    "offer_id": 13,
    "billing_model_id": 3,
    "is_completed": false,
    "is_active": true,
    "laravel_through_key": 237,
    "is_child": true
  }
}
```


# Reschedule Subscription

```php
function rescheduleSubscription(
    RescheduleSubscriptionRequest $body,
    string $domain,
    string $v3Ext,
    string $newSubId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RescheduleSubscriptionRequest`](../../doc/models/reschedule-subscription-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `newSubId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`RescheduleSubscription`](../../doc/models/reschedule-subscription.md).

## Example Usage

```php
$body = RescheduleSubscriptionRequestBuilder::init(
    '2023-04-18'
)->build();

$domain = 'domain6';

$v3Ext = 'v3_ext6';

$newSubId = 'new_sub_id2';

$subscriptionController = $client->getSubscriptionController();
$apiResponse = $subscriptionController->rescheduleSubscription(
    $body,
    $domain,
    $v3Ext,
    $newSubId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'RescheduleSubscription:';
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


# Update Subscription

```php
function updateSubscription(
    UpdateSubscriptionRequest $body,
    string $domain,
    string $v3Ext,
    string $newSubId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateSubscriptionRequest`](../../doc/models/update-subscription-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `newSubId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateSubscriptionRecurringDayWithUseNewDayFlagBillingModelId`](../../doc/models/update-subscription-recurring-day-with-use-new-day-flag-billing-model-id.md).

## Example Usage

```php
$body = UpdateSubscriptionRequestBuilder::init(
    '2023-04-18',
    3,
    true
)->build();

$domain = 'domain6';

$v3Ext = 'v3_ext6';

$newSubId = 'new_sub_id2';

$subscriptionController = $client->getSubscriptionController();
$apiResponse = $subscriptionController->updateSubscription(
    $body,
    $domain,
    $v3Ext,
    $newSubId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateSubscriptionRecurringDayWithUseNewDayFlagBillingModelId:';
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


# Update Subscription Frequency

```php
function updateSubscriptionFrequency(
    UpdateSubscriptionFrequencyRequest $body,
    string $domain,
    string $v3Ext,
    string $newSubId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateSubscriptionFrequencyRequest`](../../doc/models/update-subscription-frequency-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `newSubId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateSubscriptionFrequency`](../../doc/models/update-subscription-frequency.md).

## Example Usage

```php
$body = UpdateSubscriptionFrequencyRequestBuilder::init(
    3
)->build();

$domain = 'domain6';

$v3Ext = 'v3_ext6';

$newSubId = 'new_sub_id2';

$subscriptionController = $client->getSubscriptionController();
$apiResponse = $subscriptionController->updateSubscriptionFrequency(
    $body,
    $domain,
    $v3Ext,
    $newSubId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateSubscriptionFrequency:';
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

