# Shipping

```php
$shippingController = $client->getShippingController();
```

## Class Name

`ShippingController`

## Methods

* [Get Shipping Methods](../../doc/controllers/shipping.md#get-shipping-methods)
* [Get Shipping Method](../../doc/controllers/shipping.md#get-shipping-method)
* [Create Shipping Method](../../doc/controllers/shipping.md#create-shipping-method)
* [Update Shipping Method](../../doc/controllers/shipping.md#update-shipping-method)
* [Delete Shipping Method](../../doc/controllers/shipping.md#delete-shipping-method)


# Get Shipping Methods

Fetch a list of shipping method objects.

**Response Data**  
Response parameters expected in each shipping method object contained within the `data` field **array**:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The shipping method ID. |
| name | String | The shipping method name. |
| description | String | The shipping method description. |
| service_code | String | The shipping method service code. These codes are used per order to pass information to fulfillment and will be provided by your fulfillment provider if needed |
| threshold_amount | NULL,String(double) | If an order total is over the threshold amount, the threshold charge amount will be charged for shipping on the order |
| threshold_charge_amount | NULL,String(double) | The shipping method threshold charge amount, applies conditionally |
| freight_code | String | The shipping method freight code charge paid for carriage or transportation of goods by air, land, or sea. Enter in your Tax Fright Code if required by your Tax Provider |
| amount_trial | String(double) | Initial/trial shipping price |
| amount_recurring | String(double) | recurring subscription shipping price |
| created_at | String | A timestamp that represents when the shipping method was created. |
| updated_at | String,NULL | A timestamp that represents when the shipping method was last updated. |
| type | Object | The shipping type object associated with this shipping method. Shipping Groups house shipping codes which are typically dictated by a fulfillment provider |
| type.id | Integer | The shipping type ID. |
| type.name | String | The shipping type name. |
| type.code | String | The shipping type code. |
| type.created_at | String | A timestamp that represents when the shipping type was created. |
| type.updated_at | String,NULL | A timestamp that represents when the shipping type was last updated. |

```php
function getShippingMethods(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetShippingMethods`](../../doc/models/get-shipping-methods.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$shippingController = $client->getShippingController();
$apiResponse = $shippingController->getShippingMethods(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetShippingMethods:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Shipping Method

Fetch a specific shipping method object by ID.

**Response Data**  
Response parameters expected in the shipping method object contained within the data field **object**:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The shipping method ID. |
| name | String | The shipping method name. |
| description | String | The shipping method description. |
| service_code | String | The shipping method service code. These codes are used per order to pass information to fulfillment and will be provided by your fulfillment provider if needed |
| threshold_amount | NULL,String(double) | If an order total is over the threshold amount, the threshold charge amount will be charged for shipping on the order |
| threshold_charge_amount | NULL,String(double) | The shipping method threshold charge amount, applies conditionally |
| freight_code | String | The shipping method freight code charge paid for carriage or transportation of goods by air, land, or sea. Enter in your Tax Fright Code if required by your Tax Provider |
| amount_trial | String(double) | Initial/trial shipping price |
| amount_recurring | String(double) | recurring subscription shipping price |
| created_at | String | A timestamp that represents when the shipping method was created. |
| updated_at | String,NULL | A timestamp that represents when the shipping method was last updated. |
| type | Object | The shipping type object associated with this shipping method. Shipping Groups house shipping codes which are typically dictated by a fulfillment provider |
| type.id | Integer | The shipping type ID. |
| type.name | String | The shipping type name. |
| type.code | String | The shipping type code. |
| type.created_at | String | A timestamp that represents when the shipping type was created. |
| type.updated_at | String,NULL | A timestamp that represents when the shipping type was last updated. |

```php
function getShippingMethod(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetShippingMethod`](../../doc/models/get-shipping-method.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$shippingController = $client->getShippingController();
$apiResponse = $shippingController->getShippingMethod(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetShippingMethod:';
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
    "freight_code": "QWERTY",
    "threshold_amount": "199.99",
    "threshold_charge_amount": "15.99",
    "id": 16,
    "name": "FedEx",
    "description": "FedEx",
    "amount_trial": "5.00",
    "amount_recurring": "5.00",
    "type": {
      "id": 4,
      "name": "ALPHA",
      "code": "ALPHA",
      "created_at": {
        "date": "2022-01-13 11:18:17",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "updated_at": null
    },
    "service_code": "CODE",
    "created_at": {
      "date": "2022-01-13 11:27:17",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2022-03-03 10:27:12",
      "timezone_type": 3,
      "timezone": "America/New_York"
    }
  }
}
```


# Create Shipping Method

Fetch a specific shipping method object by ID.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| id | Required | \- | Integer | The shipping method ID. |
| name | Required | \- | String | The shipping method name. |
| description | Required | \- | String | The shipping method description. |
| service_code | Required | \- | String | The shipping method service code. These codes are used per order to pass information to fulfillment and will be provided by your fulfillment provider if needed |
| threshold_amount | Optional |  | NULL,String(double) | If an order total is over the threshold amount, the threshold charge amount will be charged for shipping on the order |
| threshold_charge_amount | Optional |  | NULL,String(double) | The shipping method threshold charge amount, applies conditionally |
| freight_code | Optional |  | String | The shipping method freight code charge paid for carriage or transportation of goods by air, land, or sea. Enter in your Tax Fright Code if required by your Tax Provider |
| amount_trial | Required | \- | String(double) | Initial/trial shipping price |
| amount_recurring | Required | \- | String(double) | recurring subscription shipping price |
| type_id | Required | \- | Integer | The existed shipping type ID. |

```php
function createShippingMethod(CreateShippingMethodRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateShippingMethodRequest`](../../doc/models/create-shipping-method-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreateShippingMethod`](../../doc/models/create-shipping-method.md).

## Example Usage

```php
$body = CreateShippingMethodRequestBuilder::init(
    'Shipping API',
    1,
    'ABC',
    'ADCFD',
    'Test Shipping API',
    10,
    200,
    50.02,
    50.02
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$shippingController = $client->getShippingController();
$apiResponse = $shippingController->createShippingMethod(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreateShippingMethod:';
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
    "freight_code": "ADCFD",
    "threshold_amount": "50.02",
    "threshold_charge_amount": "50.02",
    "id": 17,
    "name": "Shipping API",
    "description": "Test Shipping API",
    "amount_trial": "10",
    "amount_recurring": "200",
    "type": {
      "id": 1,
      "name": "First Class Mail",
      "code": "FIRST",
      "created_at": {
        "date": "2021-03-07 21:08:28",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "updated_at": null
    },
    "service_code": "ABC",
    "created_at": {
      "date": "2022-03-03 13:01:24",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2022-03-03 13:01:24",
      "timezone_type": 3,
      "timezone": "America/New_York"
    }
  }
}
```


# Update Shipping Method

Fetch a specific shipping method object by ID.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| id | Optional | \- | Integer | The shipping method ID. |
| name | Optional | \- | String | The shipping method name. |
| description | Optional | \- | String | The shipping method description. |
| service_code | Optional | \- | String | The shipping method service code. These codes are used per order to pass information to fulfillment and will be provided by your fulfillment provider if needed |
| threshold_amount | Optional |  | NULL,String(double) | If an order total is over the threshold amount, the threshold charge amount will be charged for shipping on the order |
| threshold_charge_amount | Optional |  | NULL,String(double) | The shipping method threshold charge amount, applies conditionally |
| freight_code | Optional |  | String | The shipping method freight code charge paid for carriage or transportation of goods by air, land, or sea. Enter in your Tax Fright Code if required by your Tax Provider |
| amount_trial | Optional | \- | String(double) | Initial/trial shipping price |
| amount_recurring | Optional | \- | String(double) | recurring subscription shipping price |
| type_id | Optional | \- | Integer | The existed shipping type ID. |

```php
function updateShippingMethod(
    UpdateShippingMethodRequest $body,
    string $domain,
    string $v2Ext,
    string $shippingId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateShippingMethodRequest`](../../doc/models/update-shipping-method-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `shippingId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateShippingMethod`](../../doc/models/update-shipping-method.md).

## Example Usage

```php
$body = UpdateShippingMethodRequestBuilder::init(
    1,
    'ABC',
    'ADCFD',
    'Test Shipping API',
    10,
    200,
    50.02,
    50.02
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$shippingId = 'shipping_id6';

$shippingController = $client->getShippingController();
$apiResponse = $shippingController->updateShippingMethod(
    $body,
    $domain,
    $v2Ext,
    $shippingId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateShippingMethod:';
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
    "freight_code": "ADCFD",
    "threshold_amount": "50.02",
    "threshold_charge_amount": "50.02",
    "id": 17,
    "name": "Shipping API",
    "description": "Test Shipping API",
    "amount_trial": "10",
    "amount_recurring": "200",
    "type": {
      "id": 1,
      "name": "First Class Mail",
      "code": "FIRST",
      "created_at": {
        "date": "2021-03-07 21:08:28",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "updated_at": null
    },
    "service_code": "ABC",
    "created_at": {
      "date": "2022-03-03 13:01:24",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2022-03-03 13:01:24",
      "timezone_type": 3,
      "timezone": "America/New_York"
    }
  }
}
```


# Delete Shipping Method

Delete an existing shipping method.

```php
function deleteShippingMethod(string $domain, string $v2Ext, string $shippingId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `shippingId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteShippingMethod`](../../doc/models/delete-shipping-method.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$shippingId = 'shipping_id6';

$shippingController = $client->getShippingController();
$apiResponse = $shippingController->deleteShippingMethod(
    $domain,
    $v2Ext,
    $shippingId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteShippingMethod:';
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

