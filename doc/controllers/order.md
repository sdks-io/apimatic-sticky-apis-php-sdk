# Order

```php
$orderController = $client->getOrderController();
```

## Class Name

`OrderController`

## Methods

* [Get All Subscriptions](../../doc/controllers/order.md#get-all-subscriptions)
* [Get Children Subscriptions](../../doc/controllers/order.md#get-children-subscriptions)


# Get All Subscriptions

```php
function getAllSubscriptions(string $domain, string $v3Ext, string $orderId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `orderId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetAllSubscriptions`](../../doc/models/get-all-subscriptions.md).

## Example Usage

```php
$domain = 'domain6';

$v3Ext = 'v3_ext6';

$orderId = 'order_id6';

$orderController = $client->getOrderController();
$apiResponse = $orderController->getAllSubscriptions(
    $domain,
    $v3Ext,
    $orderId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetAllSubscriptions:';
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
  "data": [
    {
      "id": 237,
      "contact_id": 181,
      "offer_type_id": 5,
      "created_at": "2023-03-20T16:38:28.000000Z",
      "updated_at": "2023-03-20T16:40:53.000000Z",
      "deleted_at": null,
      "offer_id": 16,
      "billing_model_id": 4,
      "is_completed": false,
      "is_active": false,
      "laravel_through_key": 17749,
      "is_child": false
    },
    {
      "id": 238,
      "contact_id": 181,
      "offer_type_id": 5,
      "created_at": "2023-03-20T16:38:29.000000Z",
      "updated_at": "2023-03-20T16:40:53.000000Z",
      "deleted_at": null,
      "offer_id": 13,
      "billing_model_id": 3,
      "is_completed": false,
      "is_active": false,
      "laravel_through_key": 237,
      "is_child": true
    }
  ]
}
```


# Get Children Subscriptions

```php
function getChildrenSubscriptions(string $domain, string $v3Ext, string $orderId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v3Ext` | `string` | Template, Required | - |
| `orderId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetChildrenSubscriptions`](../../doc/models/get-children-subscriptions.md).

## Example Usage

```php
$domain = 'domain6';

$v3Ext = 'v3_ext6';

$orderId = 'order_id6';

$orderController = $client->getOrderController();
$apiResponse = $orderController->getChildrenSubscriptions(
    $domain,
    $v3Ext,
    $orderId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetChildrenSubscriptions:';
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
  "data": [
    {
      "id": 238,
      "contact_id": 181,
      "offer_type_id": 5,
      "created_at": "2023-03-20T16:38:29.000000Z",
      "updated_at": "2023-03-20T16:40:53.000000Z",
      "deleted_at": null,
      "offer_id": 13,
      "billing_model_id": 3,
      "is_completed": false,
      "is_active": false,
      "laravel_through_key": 237,
      "is_child": true
    }
  ]
}
```

