# Discount

```php
$discountController = $client->getDiscountController();
```

## Class Name

`DiscountController`

## Methods

* [Add Update Discount](../../doc/controllers/discount.md#add-update-discount)
* [Destroy Discount](../../doc/controllers/discount.md#destroy-discount)


# Add Update Discount

Updates the discount for the given order subscription ID.

| Field                             | Requirement | Default | Data Type    | Description                            |
| --------------------------------- | -------- | --- | ------------ | -------------------------------------- |
| amount                              | Required | - | Numeric       | The new discount amount.                     |

```php
function addUpdateDiscount(
    AddUpdateDiscountRequest $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddUpdateDiscountRequest`](../../doc/models/add-update-discount-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`RemoveNextCouponPromoCode`](../../doc/models/remove-next-coupon-promo-code.md).

## Example Usage

```php
$body = AddUpdateDiscountRequestBuilder::init(
    5.95
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$discountController = $client->getDiscountController();
$apiResponse = $discountController->addUpdateDiscount(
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
    echo 'RemoveNextCouponPromoCode:';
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
| 422 | Unprocessable Entity | [`AddUpdateDiscountNoParametersException`](../../doc/models/add-update-discount-no-parameters-exception.md) |


# Destroy Discount

Delete the discount for the given order subscription ID.

```php
function destroyDiscount(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DestroyDiscount`](../../doc/models/destroy-discount.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$discountController = $client->getDiscountController();
$apiResponse = $discountController->destroyDiscount(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DestroyDiscount:';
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
| 422 | Unprocessable Entity | [`DestroyDiscountNoPlacedWithBillingModelsOffersException`](../../doc/models/destroy-discount-no-placed-with-billing-models-offers-exception.md) |

