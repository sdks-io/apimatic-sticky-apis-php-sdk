# Line Item Custom Options

```php
$lineItemCustomOptionsController = $client->getLineItemCustomOptionsController();
```

## Class Name

`LineItemCustomOptionsController`

## Methods

* [Get Line Item Custom Options](../../doc/controllers/line-item-custom-options.md#get-line-item-custom-options)
* [Create Update Line Item Custom Options](../../doc/controllers/line-item-custom-options.md#create-update-line-item-custom-options)
* [Delete Line Item Custom Option](../../doc/controllers/line-item-custom-options.md#delete-line-item-custom-option)
* [Filter Line Item Custom Options](../../doc/controllers/line-item-custom-options.md#filter-line-item-custom-options)


# Get Line Item Custom Options

Fetch a list of line item custom items associated with a subscription ID.  If order ID is not passed, then the platform will select the latest order associated with the subscription.\

**Request Data**\
URL Request parameters expected during this API call:

| Field    | Requirement | Default | Data Type    | Description                            |
| -------- | ----------- | ------- | ------------ | -------------------------------------- |
| order_id | Optional    | -       | Integer      | The (main) order ID associated with the subscription. If this parameter is not passed, then the platform will select the latest order on the subscription. |

**Response Data**\
Response parameters expected in each line item custom option object contained within the `data` field **array**:

| Field           | Data Type | Description                            |
| --------------- | --------- | -------------------------------------- |
| id              | Integer   | The line item custom option ID.        |
| subscription_id | String    | The line item subscription ID.         |
| name            | String    | The line item custom option name.      |
| value           | String    | The line item custom option value.     |
| order_id        | Integer   | The order_id associated with the line item. NOTE: If order_type_id is 2, this value is **NOT** the main order ID, and not displayed in the graphical user interface. |
| order_type_id   | Integer   | The order type ID associated with the line item. This field has a default value of 1. NOTE: If order_type_id is 2, then the order_id value is **NOT** the main order ID, and not displayed in the graphical user interface. |
| created_by      | Integer   | The user ID that created the line item custom option. |
| updated_by      | Integer   | The user ID that last updated the line item custom option. |
| created_at      | String    | A timestamp that represents when the line item custom option was created. |
| updated_at      | String    | A timestamp that represents when the line item custom option was last updated. |

```php
function getLineItemCustomOptions(
    int $orderId,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `int` | Query, Required | Optional parameter that represents the order ID associated with the subscription ID provided in the URL. |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$orderId = 1;

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$lineItemCustomOptionsController = $client->getLineItemCustomOptionsController();
$apiResponse = $lineItemCustomOptionsController->getLineItemCustomOptions(
    $orderId,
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


# Create Update Line Item Custom Options

Create or update line item custom options associated with a subscription ID.  If `order_id` is not passed, then the platform will select the latest order on the subscription.

**Request Data**\
Request parameters expected during this API call:

| Field            | Requirement | Default | Data Type | Description                            |
| ---------------- | ----------- | ------- | --------- | -------------------------------------- |
| order_id         | Optional    | -       | Integer   | The (main) order ID associated with the subscription. If this parameter is not passed, then the platform will select the latest order on the subscription. |
| options          | Required    | -       | Array     | An array of line item custom option objects. |
| options.\*.id    | Optional    | -       | Integer   | The line item custom option ID. If `name` or `value` is passed then the platform will perform an update on these values. |
| options.\*.name  | Conditional | -       | Integer   | The line item custom option name. This field is required if `id` is not passed. |
| options.\*.value | Conditional | -       | Integer   | The line item custom option value. This field is required if `id` is not passed. |

**Response Data**\
Response parameters expected in each line item custom option object contained within the `data` field **array**:

| Field           | Data Type | Description                            |
| --------------- | --------- | -------------------------------------- |
| id              | Integer   | The line item custom option ID.        |
| subscription_id | String    | The line item subscription ID.         |
| name            | String    | The line item custom option name.      |
| value           | String    | The line item custom option value.     |
| order_id        | Integer   | The order_id associated with the line item. NOTE: If order_type_id is 2, this value is not the main order ID, and not displayed in the graphical user interface. |
| order_type_id   | Integer   | The order type ID associated with the line item. NOTE: If order_type_id is 2, then the order_id value is not the main order ID, and not displayed in the graphical user interface. |
| created_by      | Integer   | The user ID that created the line item custom option. |
| updated_by      | Integer   | The user ID that last updated the line item custom option. |
| created_at      | String    | A timestamp that represents when the line item custom option was created. |
| updated_at      | String    | A timestamp that represents when the line item custom option was last updated. |

```php
function createUpdateLineItemCustomOptions(
    CreateUpdateLineItemCustomOptionsRequest $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateUpdateLineItemCustomOptionsRequest`](../../doc/models/create-update-line-item-custom-options-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = CreateUpdateLineItemCustomOptionsRequestBuilder::init(
    26393,
    [
        OptionCreateUpdateLineItemCustomOptionsRequestBuilder::init(
            'x_key',
            '3hdgcte83jdhac'
        )->build(),
        OptionCreateUpdateLineItemCustomOptionsRequestBuilder::init(
            'y_key',
            'dwsds7987dsfd'
        )
            ->id(1)
            ->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$lineItemCustomOptionsController = $client->getLineItemCustomOptionsController();
$apiResponse = $lineItemCustomOptionsController->createUpdateLineItemCustomOptions(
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
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Line Item Custom Option

Delete a line item custom option associated with a subscription ID. If order_id is not passed, then the platform will select the latest order on the subscription.

**Request Data**\
Request parameters expected during this API call:

| Field    | Requirement | Default | Data Type    | Description                            |
| -------- | ----------- | ------- | ------------ | -------------------------------------- |
| order_id | Optional    | -       | Integer      | The (main) order ID associated with the subscription. If this parameter is not passed, then the platform will select the latest order on the subscription. |

```php
function deleteLineItemCustomOption(
    DeleteLineItemCustomOptionRequest $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteLineItemCustomOptionRequest`](../../doc/models/delete-line-item-custom-option-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = DeleteLineItemCustomOptionRequestBuilder::init(
    26393
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$lineItemCustomOptionsController = $client->getLineItemCustomOptionsController();
$apiResponse = $lineItemCustomOptionsController->deleteLineItemCustomOption(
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
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Filter Line Item Custom Options

Filter LineItemCustomOptions by any combination of the the following fields:
`name`
`value`
`subscription_id`
`order_id`

```php
function filterLineItemCustomOptions(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$lineItemCustomOptionsController = $client->getLineItemCustomOptionsController();
$apiResponse = $lineItemCustomOptionsController->filterLineItemCustomOptions(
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

