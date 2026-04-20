# Orders

Below you will find methods related to Orders

```php
$ordersController = $client->getOrdersController();
```

## Class Name

`OrdersController`

## Methods

* [Calculate Order Total](../../doc/controllers/orders.md#calculate-order-total)
* [Calculate Recurring Total](../../doc/controllers/orders.md#calculate-recurring-total)
* [Order Compliance Consent](../../doc/controllers/orders.md#order-compliance-consent)
* [Unbundle Items](../../doc/controllers/orders.md#unbundle-items)
* [GET Assigned License Keys](../../doc/controllers/orders.md#get-assigned-license-keys)


# Calculate Order Total

Calculate the pending order total from the request.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| campaign_id | Required | \- | Integer | The campaign ID. |
| shipping_id | Conditional | \- | Integer | The shipping method ID.  <br>**For Non-Shippable** **Orders**: You can either omit this parameter or set it to an empty value.  <br>**For Shippable Orders:** Provide a valid and genuine shipping ID. |
| use_tax_provider | Optional | \- | Integer Flag | A flag that decides whether or not to use a tax integration, if configured to the campaign. |
| offers | Required | \- | Array | Array of offer objects associated with the selected campaign. |
| offers.\*.id | Required | \- | Integer | The offer ID associated to the offer object. |
| offers.\*.product_id | Required | \- | Integer | The product ID associated with the offer object. |
| offers.\*.billing_model_id | Optional | \- | Integer | The billing model ID. |
| offers.\*.variant_id | Conditional | \- | Integer | The variant ID. Must be a configured variant of the `product_id` selected. |
| offers.\*.price | Optional | \- | Float | A custom product price that will override the automated product price calculation. |
| offers.\*.quantity | Required | 1 | Integer | The product quantity for this line item. |
| offers.\*.cycles | Conditional | \- | Integer | The amount of prepaid cycles. Must be a valid number of prepaid cycles configured with the selected offer. |
| offers.\*.cycle_depth | Conditional | 1 | Integer | The cycle depth. Specified the beginning position for custom recurring offers. |
| offers.\*.trial | Optional | 0 | Integer Flag | A flag that decides whether or not to use the trial configuration associated with the selected offer. |
| offers.\*.children | Optional | \- | Array | An array of bundle child product objects. |
| offers.\*.children.\*.product_id | Conditional | \- | Integer | The custom bundle child product ID. |
| offers.\*.children.\*.quantity | Conditional | 1 | Integer | The custom bundle child product quantity. |
| location | Optional | \- | Object | An object containing customer location information. Use this to facilitate tax calculation. |
| location.country | Optional | \- | String | Customer shipping country in ISO 2 format. |
| location.postal_code | Optional | \- | String | Customer shipping zip/postal code. |
| location.state | Optional | \- | String | Customer shipping state/region. |
| promo | Optional | \- | Object | An object containing coupon code information. |
| promo.code | Conditional | \- | String | The selected coupon promo code. |
| promo.email | Conditional | \- | String | The associated customer email address. |

```php
function calculateOrderTotal(CalculateOrderTotalRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CalculateOrderTotalRequest`](../../doc/models/calculate-order-total-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CalculateOrderTotal`](../../doc/models/calculate-order-total.md).

## Example Usage

```php
$body = CalculateOrderTotalRequestBuilder::init(
    18,
    4,
    0,
    [
        OfferCalculateOrderTotalRequestBuilder::init(
            16,
            2,
            4,
            1,
            1
        )->build()
    ],
    LocationBuilder::init(
        'FL',
        'US',
        33625
    )->build(),
    PromoBuilder::init(
        'CODE100',
        'newemail@test.com'
    )->build()
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$ordersController = $client->getOrdersController();
$apiResponse = $ordersController->calculateOrderTotal(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CalculateOrderTotal:';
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
    "total": "182.05",
    "subtotal": "177.10",
    "line_items": [
      {
        "id": 2,
        "name": "Product 2",
        "qty": 1,
        "base_price": "89.00",
        "unit_price": "89.00",
        "total": "89.00",
        "is_taxable": false,
        "is_shippable": false,
        "is_prepaid": false
      },
      {
        "id": 27,
        "name": "Product 27",
        "qty": 1,
        "base_price": "88.10",
        "unit_price": "88.10",
        "total": "88.10",
        "is_taxable": false,
        "is_shippable": false,
        "is_prepaid": false
      }
    ],
    "shipping": "4.95",
    "discounts": [
      {
        "type": "promo",
        "code": "CODE100",
        "valid": false,
        "error": "Invalid Promo Code",
        "total": "0.00"
      }
    ]
  }
}
```


# Calculate Recurring Total

This API returns an array of line item calculations grouped by recurring date. To request calculations for a specific recurring date, use the "recurring_date" parameter.

To include tax calculations and exclude shipping calculations from the response, set "calculate_shipping" to true and "calculate_tax" to false in the request payload or as needed. If calculate_shipping is true or omitted, the shipping calculations will be included, and their respective arrays will be returned. If calculate_tax is true, tax calculations will be included, and their respective arrays will be returned.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| order_id | Required | \- | Integer | The Order ID. |
| recurring_date | Optional | \- | String | Fetch calculation for a particular recurring date of an order. This is an optional parameter. Value would be a date in YYYY-MM-DD format.. |
| calculate_shipping | Optional | true | Boolean | A flag that decides whether or not to calculate a shipping charges. "true" means it will calculate and "false" means it will ignore the shipping. |
| calculate_tax | Optional | false | Boolean | A flag that decides whether or not to calculate a tax charges. "true" means it will calculate all taxes and "false" means it will ignore the taxes. |

```php
function calculateRecurringTotal(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `mixed`.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$ordersController = $client->getOrdersController();
$apiResponse = $ordersController->calculateRecurringTotal(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'mixed:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Order Compliance Consent

If consent is required for an order, use this method to confirm that consent has been received

```php
function orderComplianceConsent(string $domain, string $v2Ext, string $orderId): ApiResponse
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

$ordersController = $client->getOrdersController();
$apiResponse = $ordersController->orderComplianceConsent(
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


# Unbundle Items

If consent is required for an order, use this method to confirm that consent has been received

```php
function unbundleItems(string $domain, string $v2Ext, string $orderId): ApiResponse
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

$ordersController = $client->getOrdersController();
$apiResponse = $ordersController->unbundleItems(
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


# GET Assigned License Keys

Get the License Keys for Products on an Order

```php
function getAssignedLicenseKeys(string $domain, string $v2Ext, string $orderId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `orderId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetAssignedLicenseKeys`](../../doc/models/get-assigned-license-keys.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$orderId = 'order_id6';

$ordersController = $client->getOrdersController();
$apiResponse = $ordersController->getAssignedLicenseKeys(
    $domain,
    $v2Ext,
    $orderId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetAssignedLicenseKeys:';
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
      "product_id": 456,
      "product_name": "plk product",
      "key": "licensekey50"
    }
  ]
}
```

