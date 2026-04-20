# Start Stop Reset

```php
$startStopResetController = $client->getStartStopResetController();
```

## Class Name

`StartStopResetController`

## Methods

* [Start](../../doc/controllers/start-stop-reset.md#start)
* [Stop](../../doc/controllers/start-stop-reset.md#stop)
* [Reset](../../doc/controllers/start-stop-reset.md#reset)
* [Stop on Next Success](../../doc/controllers/start-stop-reset.md#stop-on-next-success)
* [Destroy Stop on Next Success](../../doc/controllers/start-stop-reset.md#destroy-stop-on-next-success)


# Start

Starts a new subscription for the given order subscription ID.

**Response Data**\
Response parameters expected in object contained within the `data` field **object**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| errorFound                             | Integer       | 0 if no errors are present.                          |
| transactionID                             | String       | The subscription transaction identifier.                          |
| authId                             | String       | The transaction authorization identifier.                          |
| responseCode                             | Integer       | The status of the response.                          |
| responseMessage                             | String       | A message indicating the state of the order.                          |
| orderId                             | Integer       | 	The ID of the order.                          |

```php
function start(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Start`](../../doc/models/start.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$startStopResetController = $client->getStartStopResetController();
$apiResponse = $startStopResetController->start(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Start:';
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
    "errorFound": 0,
    "transactionID": "Not Available",
    "authId": "Not Available",
    "responseCode": 100,
    "responseMessage": "The order was billed successfully. The original order #10215 was archived and recurring was stopped.  New order ID#10216 was created.",
    "orderId": 10216
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 422 | Unprocessable Entity | [`StartOnAlreadyRecurringSubscriptionException`](../../doc/models/start-on-already-recurring-subscription-exception.md) |


# Stop

Stops a subscription for the given order subscription ID.

**Request Data**\
Request parameters expected during this API call:

| Field                             | Requirement | Default | Data Type    | Description                            |
| --------------------------------- | -------- | --- | ------------ | -------------------------------------- |
| cancellation_id                              | Optional | - | Integer       | The cancellation note type.                     |
| cancellation_reason                              | Optional | - | String       | The cancellation note content.                     |

```php
function stop(
    int $cancellationId,
    string $cancellationReason,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cancellationId` | `int` | Query, Required | - |
| `cancellationReason` | `string` | Query, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`StopWithCancellationReason`](../../doc/models/stop-with-cancellation-reason.md).

## Example Usage

```php
$cancellationId = 3;

$cancellationReason = 'the customer\'s cancellation reason';

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$startStopResetController = $client->getStartStopResetController();
$apiResponse = $startStopResetController->stop(
    $cancellationId,
    $cancellationReason,
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'StopWithCancellationReason:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "cancellation_id": 3,
  "cancellation_reason": "this the customer's cancellation reason"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found | [`StopInvalidRequestException`](../../doc/models/stop-invalid-request-exception.md) |


# Reset

Resets a subscription for the given order subscription ID.

**Response Data**\
Response parameters expected in object contained within the `data` field **object**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| recurring_date                             | Object       | Object that contains data pertaining to the Subscription recurring date.                          |
| recurring_date.date                             | String       | The Subscription recurring date timestamp.
.                          |
| recurring_date.timezone_type                             | String       | The transaction authorization identifier.                          |
| recurring_date.timezone                             | String       | The Subscription recurring date timestamp timezone.                          |

```php
function reset(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`Reset`](../../doc/models/reset.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$startStopResetController = $client->getStartStopResetController();
$apiResponse = $startStopResetController->reset(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'Reset:';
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
    "recurring_date": {
      "date": "2019-11-22 00:00:00.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 422 | Unprocessable Entity | [`ResetInvalidException`](../../doc/models/reset-invalid-exception.md) |


# Stop on Next Success

Stops subscription for the given order subscription ID in the next successful period.

```php
function stopOnNextSuccess(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`StopOnNextSuccess`](../../doc/models/stop-on-next-success.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$startStopResetController = $client->getStartStopResetController();
$apiResponse = $startStopResetController->stopOnNextSuccess(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'StopOnNextSuccess:';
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


# Destroy Stop on Next Success

Destroy the stop subscription for the given order subscription ID in the next successful period condition.

```php
function destroyStopOnNextSuccess(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DestroyStopOnNextSuccess`](../../doc/models/destroy-stop-on-next-success.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$startStopResetController = $client->getStartStopResetController();
$apiResponse = $startStopResetController->destroyStopOnNextSuccess(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DestroyStopOnNextSuccess:';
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

