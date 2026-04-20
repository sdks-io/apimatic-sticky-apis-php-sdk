# Line Item Management

```php
$lineItemManagementController = $client->getLineItemManagementController();
```

## Class Name

`LineItemManagementController`

## Methods

* [Update Next Recurring Date](../../doc/controllers/line-item-management.md#update-next-recurring-date)
* [Update Next Recurring Product](../../doc/controllers/line-item-management.md#update-next-recurring-product)
* [Update Next Recurring Quantity](../../doc/controllers/line-item-management.md#update-next-recurring-quantity)
* [Update Recurring Billing Model](../../doc/controllers/line-item-management.md#update-recurring-billing-model)
* [Update Next Recurring Price](../../doc/controllers/line-item-management.md#update-next-recurring-price)
* [Update Recurring Price Preservation](../../doc/controllers/line-item-management.md#update-recurring-price-preservation)


# Update Next Recurring Date

Update the next recurring date for one or more line items in a subscription.

**Request Data**\
Request parameters expected during this API call:

| Field            | Requirement | Default | Data Type | Description                            |
| ---------------- | ----------- | ------- | --------- | -------------------------------------- |
| order_id         | Conditional | -       | Integer   | The (main) order ID associated with the subscription. Required unless `subscription_id` is provided. |
| subscription_id  | Conditional | -       | String    | The subscription ID that maps to a single item associated with an order. |
| product_id       | Conditional | -       | Integer   | The product ID that maps to one or more line items associated with an order. |
| variant_id       | Conditional | -       | Integer   | The variant ID that maps to one or more line items associated with an order. |
| date             | Required    | -       | String    | The next recurring date in YYYY-MM-DD format. Must be greater than the day of the request. |

**Response Data**\
Response parameters expected in each line item custom option object contained within the `data` field **array**:

| Field                     | Data Type | Description                            |
| ------------------------- | --------- | ---------------------------------------------------------------- |
| affected_subscription_ids | Array     | An array of affected subscription IDs associated with the order. |
| update_type               | String    | Text describing the type of update that was performed.           |
| new_value                 | String    | The updated value.                                               |

**Examples**\

Update next recurring date by order ID only. This will update all line items in the order:

```
Request
{
    "order_id": 29229,
    "date": "2021-12-10"
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "40d5282d19e4a6f9a9ac2e0e7113e683",
            "ce6f12061175ea4cb86dd2a23feebd8c"
        ],
        "update_type": "Next Recurring Date",
        "new_value": "2021-12-10"
    }
}
```

Update next recurring date by subscription ID only. This will update the line item that matches the `subscription_id` parameter:

```
Request
{
    "subscription_id": "ce6f12061175ea4cb86dd2a23feebd8c",
    "date": "2021-12-15"
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "ce6f12061175ea4cb86dd2a23feebd8c"
        ],
        "update_type": "Next Recurring Date",
        "new_value": "2021-12-15"
    }
}
```

Update next recurring date by Order ID + Product ID. This will the target line items that match the `product_id` parameter:

```
Request
{
    "order_id": 29229,
    "product_id": 24,
    "date": "2021-12-09"
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "ce6f12061175ea4cb86dd2a23feebd8c"
        ],
        "update_type": "Next Recurring Date",
        "new_value": "2021-12-09"
    }
}
```

Update next recurring date by Order ID + Variant ID. This will update the target line items that match the `variant_id` parameter:

```
Request
{
    "order_id": 29219,
    "variant_id": 6,
    "date": "2021-12-21"
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "640122fc14de0cb059572861346b8ab6"
        ],
        "update_type": "Next Recurring Date",
        "new_value": "2021-12-21"
    }
}
```

```php
function updateNextRecurringDate(
    UpdateNextRecurringDateRequest $body,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateNextRecurringDateRequest`](../../doc/models/update-next-recurring-date-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateNextRecurringDateRequestBuilder::init(
    29229,
    '2021-12-10'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$lineItemManagementController = $client->getLineItemManagementController();
$apiResponse = $lineItemManagementController->updateNextRecurringDate(
    $body,
    $domain,
    $v2Ext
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


# Update Next Recurring Product

Update the next recurring product/variant for one or more line items in a subscription.

**Request Data**\
Request parameters expected during this API call:

| Field                  | Requirement | Default | Data Type | Description                            |
| ---------------------- | ----------- | ------- | --------- | -------------------------------------- |
| order_id               | Conditional | -       | Integer   | The (main) order ID associated with the subscription. Required unless `subscription_id` is provided. |
| subscription_id        | Conditional | -       | String    | The subscription ID that maps to a single item associated with an order. |
| product_id             | Conditional | -       | Integer   | The product ID that maps to one or more line items associated with an order. |
| variant_id             | Conditional | -       | Integer   | The variant ID that maps to one or more line items associated with an order. |
| next_recurring_product | Conditional | -       | Integer   | The next recurring product. Required when `next_recurring_variant` is not provided. |
| next_recurring_variant | Conditional | -       | Integer   | The next recurring product. Required when `next_recurring_product` is not provided. |

**Response Data**\
Response parameters expected in each line item custom option object contained within the `data` field **array**:

| Field                     | Data Type | Description                            |
| ------------------------- | --------- | ---------------------------------------------------------------- |
| affected_subscription_ids | Array     | An array of affected subscription IDs associated with the order. |
| update_type               | String    | Text describing the type of update that was performed.           |
| new_value                 | String    | The updated value.                                               |

**Examples**

Update next recurring product by order ID only. This will update all line items in the order:

```
Request
{
    "order_id": 29224,
    "next_recurring_product": 6
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "d22895bf2943830a8be8988d0e076c3f",
            "b59d473387b5b4fc64a95da5f240510c",
            "6cce0566e9fdfd06a1e6ce43383ce20c"
        ],
        "update_type": "Next Recurring Product",
        "new_value": "6"
    }
}
```

Update next recurring product by subscription ID only. This will update the line item that matches the `subscription_id` parameter:

```
Request
{
    "subscription_id": "b59d473387b5b4fc64a95da5f240510c",
    "next_recurring_product": 5
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "b59d473387b5b4fc64a95da5f240510c"
        ],
        "update_type": "Next Recurring Product",
        "new_value": "5"
    }
}
```

Update next recurring product by Order ID + Product ID. This will the target line items that match the `product_id` parameter:

```
Request
{
    "order_id": 29224,
    "product_id": 11,
    "next_recurring_product": 5
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "6cce0566e9fdfd06a1e6ce43383ce20c"
        ],
        "update_type": "Next Recurring Product",
        "new_value": "5"
    }
}
```

Update next recurring product by Order ID + Variant ID. This will update the target line items that match the `variant_id` parameter:

```
Request
{
    "order_id": 29219,
    "variant_id": 2,
    "next_recurring_product": 5
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "62fbc8e17931e03963151316e9c5b4ee"
        ],
        "update_type": "Next Recurring Product",
        "new_value": "5"
    }
}
```

Update next recurring variant by order ID only. This will update all line items in the order:

```
Request
{
    "order_id": 29219,
    "next_recurring_variant": 6
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "62fbc8e17931e03963151316e9c5b4ee",
            "640122fc14de0cb059572861346b8ab6"
        ],
        "update_type": "Next Recurring Variant",
        "new_value": "6"
    }
}
```

Update next recurring variant by subscription ID only. This will update the line item that matches the `subscription_id` parameter:

```
Request
{
    "subscription_id": "62fbc8e17931e03963151316e9c5b4ee",
    "next_recurring_variant": 2
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "62fbc8e17931e03963151316e9c5b4ee"
        ],
        "update_type": "Next Recurring Variant",
        "new_value": "2"
    }
}
```

Update next recurring variant by Order ID + Product ID. This will the target line items that match the `product_id` parameter:

```
Request
{
    "order_id": 29219,
    "product_id": 12,
    "next_recurring_variant": 6
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "62fbc8e17931e03963151316e9c5b4ee",
            "640122fc14de0cb059572861346b8ab6"
        ],
        "update_type": "Next Recurring Variant",
        "new_value": "6"
    }
}
```

Update next recurring variant by Order ID + Variant ID. This will update the target line items that match the `variant_id` parameter:

```
Request
{
    "order_id": 29219,
    "variant_id": 6,
    "next_recurring_variant": 2
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "640122fc14de0cb059572861346b8ab6"
        ],
        "update_type": "Next Recurring Variant",
        "new_value": "2"
    }
}
```

```php
function updateNextRecurringProduct(
    UpdateNextRecurringProductRequest $body,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateNextRecurringProductRequest`](../../doc/models/update-next-recurring-product-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateNextRecurringProductRequestBuilder::init(
    29229,
    5
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$lineItemManagementController = $client->getLineItemManagementController();
$apiResponse = $lineItemManagementController->updateNextRecurringProduct(
    $body,
    $domain,
    $v2Ext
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


# Update Next Recurring Quantity

Update the next recurring quantity for one or more line items in a subscription.

**Request Data**\
Request parameters expected during this API call:

| Field                   | Requirement | Default | Data Type | Description                            |
| ----------------------- | ----------- | ------- | --------- | -------------------------------------- |
| order_id                | Conditional | -       | Integer   | The (main) order ID associated with the subscription. Required unless `subscription_id` is provided. |
| subscription_id         | Conditional | -       | String    | The subscription ID that maps to a single item associated with an order. |
| product_id              | Conditional | -       | Integer   | The product ID that maps to one or more line items associated with an order. |
| variant_id              | Conditional | -       | Integer   | The variant ID that maps to one or more line items associated with an order. |
| next_recurring_quantity | Required    | -       | Integer   | The next recurring quantity. Must be greater than 0. |

**Response Data**\
Response parameters expected in each line item custom option object contained within the `data` field **array**:

| Field                     | Data Type | Description                            |
| ------------------------- | --------- | ---------------------------------------------------------------- |
| affected_subscription_ids | Array     | An array of affected subscription IDs associated with the order. |
| update_type               | String    | Text describing the type of update that was performed.           |
| new_value                 | String    | The updated value.                                               |

**Examples**

Update next recurring quantity by order ID only. This will update all line items in the order:

```
Request
{
    "order_id": 29242,
    "next_recurring_quantity": 2
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "846c3fab798172978c11ea68684f83d4",
            "b6f2caf04da2f3dc89bbfc47bd4d076e"
        ],
        "update_type": "Next Recurring Quantity",
        "new_value": "2"
    }
}
```

Update next recurring quantity by subscription ID only. This will update the line item that matches the `subscription_id` parameter:

```
Request
{
    "subscription_id": "b6f2caf04da2f3dc89bbfc47bd4d076e",
    "next_recurring_quantity": 3
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "b6f2caf04da2f3dc89bbfc47bd4d076e"
        ],
        "update_type": "Next Recurring Quantity",
        "new_value": "3"
    }
}
```

Update next recurring quantity by Order ID + Product ID. This will the target line items that match the `product_id` parameter:

```
Request
{
    "order_id": 29242,
    "product_id": 7,
    "next_recurring_quantity": 4
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "b6f2caf04da2f3dc89bbfc47bd4d076e"
        ],
        "update_type": "Next Recurring Quantity",
        "new_value": "4"
    }
}
```

Update next recurring quantity by Order ID + Variant ID. This will update the target line items that match the `variant_id` parameter:

```
Request
{
    "order_id": 29249,
    "variant_id": 6,
    "next_recurring_quantity": 3
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "225c0c4f0948f4ee7ba86b481580dd76"
        ],
        "update_type": "Next Recurring Quantity",
        "new_value": "3"
    }
}
```

```php
function updateNextRecurringQuantity(
    UpdateNextRecurringQuantityRequest $body,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateNextRecurringQuantityRequest`](../../doc/models/update-next-recurring-quantity-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateNextRecurringQuantityRequestBuilder::init(
    29242,
    2
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$lineItemManagementController = $client->getLineItemManagementController();
$apiResponse = $lineItemManagementController->updateNextRecurringQuantity(
    $body,
    $domain,
    $v2Ext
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


# Update Recurring Billing Model

Update the recurring billing model for one or more line items in a subscription.

**Request Data**\
Request parameters expected during this API call:

| Field            | Requirement | Default | Data Type | Description                            |
| ---------------- | ----------- | ------- | --------- | -------------------------------------- |
| order_id         | Conditional | -       | Integer   | The (main) order ID associated with the subscription. Required unless `subscription_id` is provided. |
| subscription_id  | Conditional | -       | String    | The subscription ID that maps to a single item associated with an order. |
| product_id       | Conditional | -       | Integer   | The product ID that maps to one or more line items associated with an order. |
| variant_id       | Conditional | -       | Integer   | The variant ID that maps to one or more line items associated with an order. |
| billing_model_id | Required    | -       | Integer   | The new billing model ID. |

**Response Data**\
Response parameters expected in each line item custom option object contained within the `data` field **array**:

| Field                     | Data Type | Description                            |
| ------------------------- | --------- | ---------------------------------------------------------------- |
| affected_subscription_ids | Array     | An array of affected subscription IDs associated with the order. |
| update_type               | String    | Text describing the type of update that was performed.           |
| new_value                 | String    | The updated value.                                               |

**Examples**

Update the recurring billing model by order ID only. This will update all line items in the order:

```
Request
{
    "order_id": 29257,
    "billing_model_id": 127
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "b50753ed2f30cdb3c98d25f1b0b29772",
            "a48ffbe6cb2f9609ab3bd1a41fdada4c"
        ],
        "update_type": "Billing Model",
        "new_value": "127"
    }
}
```

Update the recurring billing model by subscription ID only. This will update the line item that matches the `subscription_id` parameter:

```
Request
{
    "subscription_id": "a48ffbe6cb2f9609ab3bd1a41fdada4c",
    "billing_model_id": 102
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "a48ffbe6cb2f9609ab3bd1a41fdada4c"
        ],
        "update_type": "Billing Model",
        "new_value": "102"
    }
}
```

Update the recurring billing model by Order ID + Product ID. This will the target line items that match the `product_id` parameter:

```
Request
{
    "order_id": 29249,
    "product_id": 12,
    "billing_model_id": 102
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "6eb4e8c959330f52c81982cf83474404",
            "225c0c4f0948f4ee7ba86b481580dd76"
        ],
        "update_type": "Billing Model",
        "new_value": "102"
    }
}
```

Update the recurring billing model by Order ID + Variant ID. This will update the target line items that match the `variant_id` parameter:

```
Request
{
    "order_id": 29249,
    "variant_id": 6,
    "billing_model_id": 124
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "225c0c4f0948f4ee7ba86b481580dd76"
        ],
        "update_type": "Billing Model",
        "new_value": "124"
    }
}
```

```php
function updateRecurringBillingModel(
    UpdateRecurringBillingModelRequest $body,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateRecurringBillingModelRequest`](../../doc/models/update-recurring-billing-model-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateRecurringBillingModelRequestBuilder::init(
    29257,
    127
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$lineItemManagementController = $client->getLineItemManagementController();
$apiResponse = $lineItemManagementController->updateRecurringBillingModel(
    $body,
    $domain,
    $v2Ext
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


# Update Next Recurring Price

Update the next recurring price for one or more line items in a subscription. Preservation will be defaulted to ON when `is_preserve` is not passed.

**Request Data**\
Request parameters expected during this API call:

| Field            | Requirement | Default | Data Type    | Description                            |
| ---------------- | ----------- | ------- | ------------ | -------------------------------------- |
| order_id         | Conditional | -       | Integer      | The (main) order ID associated with the subscription. Required unless `subscription_id` is provided. |
| subscription_id  | Conditional | -       | String       | The subscription ID that maps to a single item associated with an order. |
| product_id       | Conditional | -       | Integer      | The product ID that maps to one or more line items associated with an order. |
| variant_id       | Conditional | -       | Integer      | The variant ID that maps to one or more line items associated with an order. |
| price            | Required    | -       | Float        | The next recurring price. |
| is_preserve      | Optional    | 1       | Integer Flag | The next recurring price preservation flag.  Defaulted to 1. |

**Response Data**\
Response parameters expected in each line item custom option object contained within the `data` field **array**:

| Field                     | Data Type | Description                            |
| ------------------------- | --------- | ---------------------------------------------------------------- |
| affected_subscription_ids | Array     | An array of affected subscription IDs associated with the order. |
| update_type               | String    | Text describing the type of update that was performed.           |
| new_value                 | String    | The updated value.                                               |

**Examples**

Update the next recurring price by order ID only. This will update all line items in the order:

```
Request
{
    "order_id": 29249,
    "price": 12.99
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "6eb4e8c959330f52c81982cf83474404",
            "225c0c4f0948f4ee7ba86b481580dd76"
        ],
        "update_type": "Next Recurring Price",
        "new_value": "12.99"
    }
}
```

Update the next recurring price by subscription ID only. This will update the line item that matches the `subscription_id` parameter:

```
Request
{
    "subscription_id": "225c0c4f0948f4ee7ba86b481580dd76",
    "price": 13.98
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "225c0c4f0948f4ee7ba86b481580dd76"
        ],
        "update_type": "Next Recurring Price",
        "new_value": "13.98"
    }
}
```

Update the next recurring price by Order ID + Product ID. This will the target line items that match the `product_id` parameter:

```
Request
{
    "order_id": 29249,
    "product_id": 12,
    "price": 2.99
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "6eb4e8c959330f52c81982cf83474404",
            "225c0c4f0948f4ee7ba86b481580dd76"
        ],
        "update_type": "Next Recurring Price",
        "new_value": "2.99"
    }
}
```

Update the next recurring price by Order ID + Variant ID. This will update the target line items that match the `variant_id` parameter:

```
Request
{
    "order_id": 29249,
    "variant_id": 6,
    "price": 12.99
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "225c0c4f0948f4ee7ba86b481580dd76"
        ],
        "update_type": "Next Recurring Price",
        "new_value": "12.99"
    }
}
```

```php
function updateNextRecurringPrice(
    UpdateNextRecurringPriceRequest $body,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateNextRecurringPriceRequest`](../../doc/models/update-next-recurring-price-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateNextRecurringPriceRequestBuilder::init(
    29249,
    12.99
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$lineItemManagementController = $client->getLineItemManagementController();
$apiResponse = $lineItemManagementController->updateNextRecurringPrice(
    $body,
    $domain,
    $v2Ext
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


# Update Recurring Price Preservation

Update the next recurring price preservation for one or more line items in a subscription. If set to 0, then any custom next recurring prices will not take effect upon rebill.

**Request Data**\
Request parameters expected during this API call:

| Field            | Requirement | Default | Data Type    | Description                            |
| ---------------- | ----------- | ------- | ------------ | -------------------------------------- |
| order_id         | Conditional | -       | Integer      | The (main) order ID associated with the subscription. Required unless `subscription_id` is provided. |
| subscription_id  | Conditional | -       | String       | The subscription ID that maps to a single item associated with an order. |
| product_id       | Conditional | -       | Integer      | The product ID that maps to one or more line items associated with an order. |
| variant_id       | Conditional | -       | Integer      | The variant ID that maps to one or more line items associated with an order. |
| is_preserve      | Required    | -       | Integer Flag | The next recurring price preservation flag. |

**Response Data**\
Response parameters expected in each line item custom option object contained within the `data` field **array**:

| Field                     | Data Type | Description                            |
| ------------------------- | --------- | ---------------------------------------------------------------- |
| affected_subscription_ids | Array     | An array of affected subscription IDs associated with the order. |
| update_type               | String    | Text describing the type of update that was performed.           |
| new_value                 | String    | The updated value.                                               |

**Examples**

Update the next recurring price preservation by order ID only. This will update all line items in the order:

```
Request
{
    "order_id": 29249,
    "is_preserve": 1
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "6eb4e8c959330f52c81982cf83474404",
            "225c0c4f0948f4ee7ba86b481580dd76"
        ],
        "update_type": "Recurring Price Preservation",
        "new_value": "1"
    }
}
```

Update the next recurring price preservation by subscription ID only. This will update the line item that matches the `subscription_id` parameter:

```
Request
{
    "subscription_id": "6eb4e8c959330f52c81982cf83474404",
    "is_preserve": 0
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "6eb4e8c959330f52c81982cf83474404"
        ],
        "update_type": "Recurring Price Preservation",
        "new_value": "0"
    }
}
```

Update the next recurring price preservation by Order ID + Product ID. This will the target line items that match the `product_id` parameter:

```
Request
{
    "order_id": 29249,
    "product_id": 12,
    "is_preserve": 1
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "6eb4e8c959330f52c81982cf83474404",
            "225c0c4f0948f4ee7ba86b481580dd76"
        ],
        "update_type": "Recurring Price Preservation",
        "new_value": "1"
    }
}
```

Update the next recurring price preservation by Order ID + Variant ID. This will update the target line items that match the `variant_id` parameter:

```
Request
{
    "order_id": 29249,
    "variant_id": 6,
    "is_preserve": 0
}

Response
{
    "status": "SUCCESS",
    "data": {
        "affected_subscription_ids": [
            "225c0c4f0948f4ee7ba86b481580dd76"
        ],
        "update_type": "Recurring Price Preservation",
        "new_value": "0"
    }
}
```

```php
function updateRecurringPricePreservation(
    UpdateRecurringPricePreservationRequest $body,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateRecurringPricePreservationRequest`](../../doc/models/update-recurring-price-preservation-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateRecurringPricePreservationRequestBuilder::init(
    29229,
    1
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$lineItemManagementController = $client->getLineItemManagementController();
$apiResponse = $lineItemManagementController->updateRecurringPricePreservation(
    $body,
    $domain,
    $v2Ext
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

