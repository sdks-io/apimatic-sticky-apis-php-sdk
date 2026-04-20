# Payment Types Methods

```php
$paymentTypesMethodsController = $client->getPaymentTypesMethodsController();
```

## Class Name

`PaymentTypesMethodsController`

## Methods

* [Get Payment Types](../../doc/controllers/payment-types-methods.md#get-payment-types)
* [Get Payment Methods](../../doc/controllers/payment-types-methods.md#get-payment-methods)


# Get Payment Types

Fetch a list of all payment method types

**Response Data**\
Response parameters expected in payment method type object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The payment method type ID.
| value | String | The payment method type name.

```php
function getPaymentTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetPaymentTypes`](../../doc/models/get-payment-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$paymentTypesMethodsController = $client->getPaymentTypesMethodsController();
$apiResponse = $paymentTypesMethodsController->getPaymentTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetPaymentTypes:';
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
  "current_page": 1,
  "data": [
    {
      "id": 2,
      "name": "checking"
    },
    {
      "id": 1,
      "name": "credit_card"
    }
  ],
  "first_page_url": "https://dnvbdemo.sticky.io/api/v2/payments/types?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "https://dnvbdemo.sticky.io/api/v2/payments/types?page=1",
  "next_page_url": null,
  "path": "https://dnvbdemo.sticky.io/api/v2/payments/types",
  "per_page": 15,
  "prev_page_url": null,
  "to": 2,
  "total": 2
}
```


# Get Payment Methods

Fetch a list of all payment methods

**Response Data**\
Response parameters expected in payment method object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The payment method ID.
| name | String | The payment method name.
| description | String | The payment method description.
| is_cc_brand | Integer Flag | Determines whether or not the payment method type is CC (Credit Card).

```php
function getPaymentMethods(int $searchIsCcBrand, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `searchIsCcBrand` | `int` | Query, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetPaymentMethodsWithSearch`](../../doc/models/get-payment-methods-with-search.md).

## Example Usage

```php
$searchIsCcBrand = Liquid error: Value cannot be null. (Parameter 'key');

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$paymentTypesMethodsController = $client->getPaymentTypesMethodsController();
$apiResponse = $paymentTypesMethodsController->getPaymentMethods(
    $searchIsCcBrand,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetPaymentMethodsWithSearch:';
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
  "current_page": 1,
  "data": [
    {
      "id": 3,
      "name": "amex",
      "description": "American Express",
      "is_cc_brand": 1
    },
    {
      "id": 6,
      "name": "aura",
      "description": "Aura",
      "is_cc_brand": 1
    },
    {
      "id": 38,
      "name": "diners",
      "description": "Diners",
      "is_cc_brand": 1
    },
    {
      "id": 40,
      "name": "discover",
      "description": "Discover",
      "is_cc_brand": 1
    },
    {
      "id": 50,
      "name": "hipercard",
      "description": "Hipercard",
      "is_cc_brand": 1
    },
    {
      "id": 54,
      "name": "maestro",
      "description": "Maestro",
      "is_cc_brand": 1
    },
    {
      "id": 55,
      "name": "master",
      "description": "Master Card",
      "is_cc_brand": 1
    },
    {
      "id": 66,
      "name": "redecard_webs_master",
      "description": "Redecard Webservice Mastercard",
      "is_cc_brand": 1
    },
    {
      "id": 67,
      "name": "redecard_webs_visa",
      "description": "Redecard Webservice Visa",
      "is_cc_brand": 1
    },
    {
      "id": 71,
      "name": "solo",
      "description": "Solo",
      "is_cc_brand": 1
    },
    {
      "id": 72,
      "name": "switch",
      "description": "Switch",
      "is_cc_brand": 1
    },
    {
      "id": 78,
      "name": "visa",
      "description": "Visa",
      "is_cc_brand": 1
    },
    {
      "id": 79,
      "name": "jcb",
      "description": "JCB",
      "is_cc_brand": 1
    }
  ],
  "first_page_url": "https://dnvbdemo.sticky.io/api/v2/payments/methods?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "https://dnvbdemo.sticky.io/api/v2/payments/methods?page=1",
  "next_page_url": null,
  "path": "https://dnvbdemo.sticky.io/api/v2/payments/methods",
  "per_page": 100,
  "prev_page_url": null,
  "to": 13,
  "total": 13
}
```

