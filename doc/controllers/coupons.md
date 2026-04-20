# Coupons

```php
$couponsController = $client->getCouponsController();
```

## Class Name

`CouponsController`

## Methods

* [Get Coupon Profiles](../../doc/controllers/coupons.md#get-coupon-profiles)
* [Create Coupon Profile](../../doc/controllers/coupons.md#create-coupon-profile)
* [Get Coupon Profile](../../doc/controllers/coupons.md#get-coupon-profile)
* [Update Coupon Profile](../../doc/controllers/coupons.md#update-coupon-profile)
* [Delete Coupon Profile](../../doc/controllers/coupons.md#delete-coupon-profile)
* [Delete Order Coupon](../../doc/controllers/coupons.md#delete-order-coupon)


# Get Coupon Profiles

Fetch a list of all coupon profiles

**Response Data**  
Response parameters expected in coupon profile object contained within the `data` field **array**:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The coupon profile ID. |
| type_id | Integer | The coupon type ID. |
| name | String | The coupon profile name. |
| description | String | The coupon profile description. |
| use_count | Integer | The coupon profile usage count. |
| discount_amount discount_amt | Float | Coupon profile discount amount. |
| discount_percent discount_pct | Float | Coupon profile discount percentage. |
| minimum_purchase | Float | Coupon profile minimum purchase amount. |
| is_lifetime | Integer Flag | Specifies whether or not a coupon profile will be used throughout the life of a subscription. |
| product_id | Integer | The product ID. |
| variant_id | Integer | The variant ID. |
| minimum_quantity min_qty | Integer | Minimum purchase quantity required to activate coupon profile. If BOGO this is going to be the `buy` quantity. |
| maximum_quantity max_qty | Integer | Maximum purchase quantity to apply product coupon to. If BOGO this is going to be the `get` quantity. |
| is_bogo | Integer Flag | The coupon profile's buy one get one status. |
| is_active | Integer Flag | The coupon profile active status. |
| created_at | Object | Object that contains data pertaining to the coupon profile's creation. |
| created_at.date | String | The coupon profile creation timestamp. |
| created_at.timezone_type | String | The coupon profile timezone type ID. |
| created_at.timezone | String | The coupon profile creation timestamp timezone. |
| updated_at | Object | Object that contains data pertaining to the coupon profile's last update timestamp. |
| updated_at.date | String | The coupon profile last updated timestamp. |
| updated_at.timezone_type | String | The coupon profile timezone type ID. |
| updated_at.timezone | String | The coupon profile last update timestamp timezone. |
| expires_at | Object | Object that contains data pertaining to the coupon profile's expiration. |
| expires_at.date | String | The coupon profile expiration timestamp. |
| expires_at.timezone_type | String | The coupon profile timezone type ID. |
| expires_at.timezone | String | The coupon profile expiration timestamp timezone. |
| is_free_shipping | Integer Flag | Specifies whether or not a coupon profile will make the shipping to be free. |
| promo_code_count | Integer | The coupon profile promo codes count. |
| limits | Object | An object containing the coupon profile limits. |
| limits.total | Integer | The maximum number of times a coupon profile may be used globally by any customer. |
| limits.per_customer | Integer | The maximum number of times a coupon profile may be used by a single customer. |
| limits.per_code | Integer | The maximum number of times a promo code may be used globally by any customer. |
| limits.per_code_per_customer | Integer | The maximum number of times a promo code may be used by a single customer. |
| creator | Object | Object that contains data pertaining to the admin user that created the coupon profile. |
| creator.department_id | Integer | Department ID associated with the admin user. |
| creator.timezone | String | The admin user timezone. |
| creator.id | Integer | The admin user ID. |
| creator.is_active | Integer Flag | The admin user active status. |
| creator.name | String | The admin user name. |
| creator.email | String | The admin user email. |
| creator.call_center_provider_id | Integer | The call center provider ID associated with the admin user. |
| updator | Object | Object that contains data pertaining to the admin user that last updated the coupon profile. |
| updator.department_id | Integer | Department ID associated with the admin user. |
| updator.timezone | String | The admin user timezone. |
| updator.id | Integer | The admin user ID. |
| updator.is_active | Integer Flag | The admin user active status. |
| updator.name | String | The admin user name. |
| updator.email | String | The admin user email. |
| updator.call_center_provider_id | Integer | The call center provider ID associated with the admin user |
| products | Array | Array of products objects associated with the coupon profile. |
| products.\*.id | Integer | The product's list ID. |
| products.\*.coupon_id | Integer | The coupon ID. |
| products.\*.product_id | Integer | The product ID. |
| products.\*.variant_id | Integer | The variant ID. |
| promo_codes | Array | Array of promo_codes objects associated with the coupon profile. |
| promo_codes.\*.id | Integer | The promo code ID. |
| promo_codes.\*.use_count | Integer | The promo code usage count. |
| promo_codes.\*.code | String | The promo code. |
| promo_codes.\*.is_active | Integer Flag | The promo code active status. |
| promo_codes.\*.is_deleted | Integer Flag | The promo code deleted status. |
| promo_codes.\*.created_at | Object | Object that contains data pertaining to the promo code's creation. |
| promo_codes.\*.created_at.date | String | The promo code creation timestamp. |
| promo_codes.\*.created_at.timezone_type | String | The promo code timezone type ID. |
| promo_codes.\*.created_at.timezone | String | The promo code creation timestamp timezone. |
| promo_codes.\*.created_by | Integer | The user ID that created the promo code. |

```php
function getCouponProfiles(string $domain, string $v2Ext): ApiResponse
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

$couponsController = $client->getCouponsController();
$apiResponse = $couponsController->getCouponProfiles(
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


# Create Coupon Profile

Create a new coupon profile. For the `promo_codes` array, you make either pass an id of an existing promo code or you can pass the `code` and a new promo code will be generated. For meta data like `type_id` and the like, see the Coupon / Meta folder

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| name | Required | - | String | The coupon profile name between 1-30.
| description | Required | - | String | The coupon profile description between 1-255.
| type_id | Required | - | Integer | The coupon type ID.
| discount | Required | - | Object | The coupon discount object associated with coupon profile.
| discount.type_id | Required | - | Integer | The coupon discount type ID.
| discount.amount | Required Sometimes | - | Float | The coupon discount amount. Required if `discount.type_id` is a `Dollar`
| discount.percent | Required Sometimes | - | Integer | The coupon discount percent  between 1-100. Required if `discount.type_id` is a `Percent`.
| discount.behavior_type_id | Required Sometimes | - | Integer | The coupon discount behavior type ID.
| minimum_purchase | Required | - | Float | Coupon profile minimum purchase amount.
| product_id | Optional | null | Integer | Coupon profile product ID.
| variant_id | Optional | null | Integer | Coupon profile variant ID.
| products | Required Sometimes | - | Array | Array of products objects associated with the coupon profile. Required if `type_id` is a `Product` and if `product_id` and `variant_id` are not provided.
| products.\*.product_id | Required | - | Integer | The product ID.
| products.\*.variant_id | Required | - | Integer | The variant ID.
| minimum_quantity | Required Sometimes | 0 | Integer | Minimum purchase quantity required to activate coupon profile minimum 1. Required if `type_id` is a `Product` and if the `bogo` object is not provided
| maximum_quantity | Required Sometimes | 0 | Integer | Maximum purchase quantity to apply product coupon to minimum 1. Required if `type_id` is a `Product` and if the `bogo` object is not provided
| is_lifetime | Optional | 0 | Integer Flag | Specifies whether or not a coupon profile will be used throughout the life of a subscription.
| is_free_shipping | Optional | 0 | Integer Flag | Specifies whether or not a coupon profile will make the shipping to be free.
| expiration | Optional | - | Object | Object that contains data pertaining to the coupon profile's expiration.
| expiration.date | Required | - | date | The coupon profile expiration date YYYY-MM-DD format.
| expiration.timezone | Required | - | String | The coupon profile expiration valid timezone name.
| limits | Optional | - | Object | An object containing the coupon profile limits.
| limits.total | Required | - | Integer | The maximum number of times a coupon profile may be used globally by any customer.
| limits.per_customer | Required | - | Integer | The maximum number of times a coupon profile may be used by a single customer.
| limits.per_code | Required | - | Integer | The maximum number of times a promo code may be used globally by any customer.
| limits.per_code_per_customer | Required | - | Integer | The maximum number of times a promo code may be used by a single customer.
| promo_codes | Required Sometimes | - | Array | Array of products objects associated with the coupon profile.
| promo_codes.\*.code | Required Sometimes | - | String | The promo code between 1-30 symbols. Required if `promo_codes.*.id` is not provided, will be created a new one.
| promo_codes.\*.id | Required Sometimes | - | Integer | The promo code ID. Required if `promo_codes.*.code` is not provided
| bogo | Required Sometimes | - | Object | The coupon discount object associated with coupon profile. Required if `type_id` is a `Product` and `minimum_quantity` is not provided.
| bogo.buy | Required | - | Integer | Count of products to buy to use the BOGO. Will overwrite `minimum_quantity`
| bogo.get | Required | - | Integer | Count of discounted products when the BOGO requirement is met. Will overwrite `maximum_quantity`

```php
function createCouponProfile(CreateCouponProfileRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCouponProfileRequest`](../../doc/models/create-coupon-profile-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreateProductCouponProfile`](../../doc/models/create-product-coupon-profile.md).

## Example Usage

```php
$body = CreateCouponProfileRequestBuilder::init(
    'Order Coupon Example',
    'This is an order coupon example',
    1,
    0,
    0,
    1,
    ExpirationBuilder::init(
        '2021-09-21',
        'America/New_York'
    )->build(),
    LimitsCreateCouponProfileRequestBuilder::init(
        10,
        0,
        4,
        5
    )->build(),
    [
        PromoCodeBuilder::init(
            'OrderCouponABC'
        )->build()
    ],
    DiscountCreateCouponProfileRequestBuilder::init(
        34,
        36,
        99
    )->build()
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$couponsController = $client->getCouponsController();
$apiResponse = $couponsController->createCouponProfile(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreateProductCouponProfile:';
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
    "id": 29,
    "type_id": 2,
    "name": "Example Product Coupon Profile",
    "description": "The is an example coupon profile",
    "use_count": 0,
    "discount_amt": "3.43",
    "discount_pct": "0.00",
    "minimum_purchase": "0.00",
    "is_lifetime": 0,
    "product_id": 4,
    "variant_id": 1,
    "min_qty": 1,
    "max_qty": 2,
    "is_bogo": 0,
    "discount_amount": "3.43",
    "discount_percent": "0.00",
    "minimum_quantity": 1,
    "maximum_quantity": 2,
    "is_active": 1,
    "created_at": {
      "date": "2020-09-21 09:01:57",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2020-09-21 09:01:57",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "expires_at": {
      "date": "2021-09-21 00:00:00",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "is_free_shipping": 1,
    "promo_code_count": 1,
    "limits": {
      "total": 5,
      "per_customer": 7,
      "per_code": 8,
      "per_code_per_customer": 9
    },
    "creator": {
      "department_id": 3,
      "timezone": "America/New_York",
      "id": 2,
      "is_active": 1,
      "name": "Primary Admin",
      "username": "primary_admin",
      "email": "developers@sticky.io",
      "call_center_provider_id": 0
    },
    "updator": {
      "department_id": 3,
      "timezone": "America/New_York",
      "id": 2,
      "is_active": 1,
      "name": "Primary Admin",
      "username": "primary_admin",
      "email": "developers@sticky.io",
      "call_center_provider_id": 0
    }
  }
}
```


# Get Coupon Profile

Fetch a single coupon profile

**Response Data**\
Response parameters expected in coupon profile object contained within the `data` field **object**:

| Field | Data Type | Description
| --------------------------------------- | ------------ | -------------------------------------- |
| id | Integer | The coupon profile ID.
| type_id | Integer | The coupon type ID.
| name | String | The coupon profile name.
| description | String | The coupon profile description.
| use_count | Integer | The coupon profile usage count.
| discount_amount discount_amt | Float | Coupon profile discount amount.
| discount_percent discount_pct | Float | Coupon profile discount percentage.
| minimum_purchase | Float | Coupon profile minimum purchase amount.
| is_lifetime | Integer Flag | Specifies whether or not a coupon profile will be used throughout the life of a subscription.
| product_id | Integer | The product ID.
| variant_id | Integer | The variant ID.
| minimum_quantity min_qty | Integer | Minimum purchase quantity required to activate coupon profile. If BOGO this is going to be the `buy` quantity.
| maximum_quantity max_qty | Integer | Maximum purchase quantity to apply product coupon to. If BOGO this is going to be the `get` quantity.
| is_bogo | Integer Flag | The coupon profile's buy one get one status.
| is_active | Integer Flag | The coupon profile active status.
| created_at | Object | Object that contains data pertaining to the coupon profile's creation.
| created_at.date | String | The coupon profile creation timestamp.  
| created_at.timezone_type | String | The coupon profile timezone type ID.  
| created_at.timezone | String | The coupon profile creation timestamp timezone.
| updated_at | Object | Object that contains data pertaining to the coupon profile's last update timestamp.
| updated_at.date | String | The coupon profile last updated timestamp.
| updated_at.timezone_type | String | The coupon profile timezone type ID.
| updated_at.timezone | String | The coupon profile last update timestamp timezone.
| expires_at | Object | Object that contains data pertaining to the coupon profile's expiration.
| expires_at.date | String | The coupon profile expiration timestamp.  
| expires_at.timezone_type | String | The coupon profile timezone type ID.  
| expires_at.timezone | String | The coupon profile expiration timestamp timezone.
| is_free_shipping | Integer Flag | Specifies whether or not a coupon profile will make the shipping to be free.
| promo_code_count | Integer | The coupon profile promo codes count.
| limits | Object | An object containing the coupon profile limits.
| limits.total | Integer | The maximum number of times a coupon profile may be used globally by any customer.
| limits.per_customer | Integer | The maximum number of times a coupon profile may be used by a single customer.
| limits.per_code | Integer | The maximum number of times a promo code may be used globally by any customer.
| limits.per_code_per_customer | Integer | The maximum number of times a promo code may be used by a single customer.
| creator | Object | Object that contains data pertaining to the admin user that created the coupon profile.
| creator.department_id | Integer | Department ID associated with the admin user.
| creator.timezone | String | The admin user timezone.
| creator.id | Integer | The admin user ID.
| creator.is_active | Integer Flag | The admin user active status.
| creator.name | String | The admin user name.
| creator.email | String | The admin user email.
| creator.call_center_provider_id | Integer | The call center provider ID associated with the admin user.
| updator | Object | Object that contains data pertaining to the admin user that last updated the coupon profile.
| updator.department_id | Integer | Department ID associated with the admin user.
| updator.timezone | String | The admin user timezone.
| updator.id | Integer | The admin user ID.
| updator.is_active | Integer Flag | The admin user active status.
| updator.name | String | The admin user name.
| updator.email | String | The admin user email.
| updator.call_center_provider_id | Integer | The call center provider ID associated with the admin user
| products | Array | Array of products objects associated with the coupon profile.
| products.\*.id | Integer | The product's list ID.
| products.\*.coupon_id | Integer | The coupon ID.
| products.\*.product_id | Integer | The product ID.
| products.\*.variant_id | Integer | The variant ID.
| promo_codes | Array | Array of products objects associated with the coupon profile.
| promo_codes.\*.id | Integer | The promo code ID.
| promo_codes.\*.use_count | Integer | The promo code usage count.
| promo_codes.\*.code | String | The promo code.
| promo_codes.\*.is_active | Integer Flag | The promo code active status.
| promo_codes.\*.is_deleted | Integer Flag | The promo code deleted status.
| promo_codes.\*.created_at | Object | Object that contains data pertaining to the promo code's creation.
| promo_codes.\*.created_at.date | String | The promo code creation timestamp.  
| promo_codes.\*.created_at.timezone_type | String | The promo code timezone type ID.  
| promo_codes.\*.created_at.timezone | String | The promo code creation timestamp timezone.
| promo_codes.\*.created_by | Integer | The user ID that created the promo code.

```php
function getCouponProfile(string $domain, string $v2Ext, string $couponId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `couponId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetCouponProfile`](../../doc/models/get-coupon-profile.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$couponId = 'coupon_id2';

$couponsController = $client->getCouponsController();
$apiResponse = $couponsController->getCouponProfile(
    $domain,
    $v2Ext,
    $couponId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetCouponProfile:';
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
    "id": 1,
    "name": "Coupon test",
    "description": "test",
    "use_count": 6,
    "discount_amt": "2.00",
    "discount_pct": "0.00",
    "minimum_purchase": "0.00",
    "is_lifetime": 0,
    "created_by": 1,
    "created_at": {
      "date": "2018-05-11 13:13:56.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_by": 1,
    "updated_at": {
      "date": "2018-10-02 16:45:44.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "expires_at": null,
    "is_free_shipping": 0,
    "promo_code_count": 1,
    "limits": null,
    "creator": {
      "department_id": 0,
      "id": 1,
      "is_active": 1,
      "name": "Lime Light CRM",
      "email": "admin@limelightcrm.com",
      "call_center_provider_id": 0
    },
    "updator": {
      "department_id": 0,
      "id": 1,
      "is_active": 1,
      "name": "Lime Light CRM",
      "email": "admin@limelightcrm.com",
      "call_center_provider_id": 0
    },
    "promo_codes": [
      {
        "id": 2,
        "code": "2DOLLAR",
        "use_count": 3
      }
    ]
  }
}
```


# Update Coupon Profile

Update an existing coupon profile. For the `promo_codes` array, you make either pass an id of an existing promo code or you can pass the `code` and a new promo code will be generated. For meta data like `type_id` and the like, see the Coupon Meta folder. For payload examples, see the Create Coupon Profile method

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| name | Optional | \- | String | The coupon profile name between 1-30 symbols. |
| description | Optional | \- | String | The coupon profile description 1-255 symbols. |
| type_id | Optional | \- | Integer | The coupon type ID. |
| discount | Optional | \- | Object | The coupon discount object associated with coupon profile. |
| discount.type_id | Optional | \- | Integer | The coupon discount type ID. |
| discount.amount | Optional | \- | Float | The coupon discount amount. |
| discount.percent | Optional | \- | Integer | The coupon discount percent between 1-100. |
| discount.behavior_type_id | Optional | \- | Integer | The coupon discount behavior type ID. |
| minimum_purchase | Optional | \- | Float | Coupon profile minimum purchase amount. |
| product_id | Optional | null | Integer | Coupon profile product ID. |
| variant_id | Optional | null | Integer | Coupon profile variant ID. |
| products | Optional | \- | Array | Array of products objects associated with the coupon profile. |
| products.\*.product_id | Required | \- | Integer | The product ID. |
| products.\*.variant_id | Required | \- | Integer | The variant ID. |
| minimum_quantity | Optional | 0 | Integer | Minimum purchase quantity required to activate coupon profile minimum 1. |
| maximum_quantity | Optional | 0 | Integer | Maximum purchase quantity to apply product coupon to minimum 1. |
| is_lifetime | Optional | 0 | Integer Flag | Specifies whether or not a coupon profile will be used throughout the life of a subscription. |
| is_free_shipping | Optional | 0 | Integer Flag | Specifies whether or not a coupon profile will make the shipping to be free. |
| expiration | Optional | \- | Object | Object that contains data pertaining to the coupon profile's expiration. |
| expiration.date | Required | \- | date | The coupon profile expiration date YYYY-MM-DD format. |
| expiration.timezone | Required | \- | String | The coupon profile expiration valid timezone name. |
| limits | Optional | \- | Object | An object containing the coupon profile limits. |
| limits.total | Required | \- | Integer | The maximum number of times a coupon profile may be used globally by any customer. |
| limits.per_customer | Required | \- | Integer | The maximum number of times a coupon profile may be used by a single customer. |
| limits.per_code | Required | \- | Integer | The maximum number of times a promo code may be used globally by any customer. |
| limits.per_code_per_customer | Required | \- | Integer | The maximum number of times a promo code may be used by a single customer. |
| add_promocodes | optional |  | boolean (0,1) | 0 means we will remove old promocodes and 1 means we will not remove old promo codes and add the new ones. If we will not passing this parameter then it will simply go with default behaviour and replace old promocodes with new ones. And this will only work if we have promocodes array ofcourse. |
| promo_codes | Optional | \- | Array | Array of products objects associated with the coupon profile. |
| promo_codes.\*.code | Required Sometimes | \- | String | The promo code between 1-30 symbols. Required if `promo_codes.\\\\*.id` is not provided, will be created a new one. |
| promo_codes.\*.id | Required Sometimes | \- | Integer | The promo code ID. Required if `promo_codes.\\\\*.code` is not provided |
| bogo | Optional | \- | Object | The coupon discount object associated with coupon profile. |
| bogo.buy | Required | \- | Integer | Count of products to buy to use the BOGO. Will overwrite `minimum_quantity` |
| bogo.get | Required | \- | Integer | Count of discounted products when the BOGO requirement is met. Will overwrite `maximum_quantity` |

```php
function updateCouponProfile(string $domain, string $v2Ext, string $couponId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `couponId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$couponId = 'coupon_id2';

$couponsController = $client->getCouponsController();
$apiResponse = $couponsController->updateCouponProfile(
    $domain,
    $v2Ext,
    $couponId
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


# Delete Coupon Profile

Delete an existing coupon profile

```php
function deleteCouponProfile(string $domain, string $v2Ext, string $couponId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `couponId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$couponId = 'coupon_id2';

$couponsController = $client->getCouponsController();
$apiResponse = $couponsController->deleteCouponProfile(
    $domain,
    $v2Ext,
    $couponId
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


# Delete Order Coupon

Remove the coupon from the next recurring order.

#### **Conditions for Coupon Removal**

To be eligible for coupon removal from the next recurring order, an order must meet the following conditions:

1. **Order Status**: The order must not be pending, deleted, or on hold.

2. **Recurring Status**: The order must be recurring-enabled, with a non-empty recurring date.

3. **Coupon Status**: A coupon must be currently applied to the order.

If the provided order meets these criteria, the coupon can be removed for the next recurring order in the subscription.

- **Parameters**:
  
  - `{{order_id}}`: Replace this placeholder with the specific order ID or use an applicable child order ID that has a coupon applied and is pending recurrence.

The coupon will be removed for the next recurring order in the subscription chain.

```php
function deleteOrderCoupon(string $domain, string $v2Ext): ApiResponse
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

$couponsController = $client->getCouponsController();
$apiResponse = $couponsController->deleteOrderCoupon(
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

