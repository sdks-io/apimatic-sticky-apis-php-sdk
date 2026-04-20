# Promo Codes

```php
$promoCodesController = $client->getPromoCodesController();
```

## Class Name

`PromoCodesController`

## Methods

* [Get Promo Codes](../../doc/controllers/promo-codes.md#get-promo-codes)
* [Get Profile Promo Codes](../../doc/controllers/promo-codes.md#get-profile-promo-codes)
* [Create Promo Code](../../doc/controllers/promo-codes.md#create-promo-code)
* [Delete Promo Code](../../doc/controllers/promo-codes.md#delete-promo-code)


# Get Promo Codes

Fetch a list of all promo codes

**Response Data**\
Response parameters expected in promo code object contained within the `data` field **array**:

| Field | Data Type | Description
| --------------------------------------- | ------------ | -------------------------------------- |
| id | Integer | The promo code ID.
| use_count | Integer | The promo code usage count.
| code | String | The promo code.
| is_active | Integer Flag | The promo code active status.
| is_deleted | Integer Flag | The promo code deleted status.
| created_at | Object | Object that contains data pertaining to the promo code's creation.
| created_at.date | String | The promo code creation timestamp.  
| created_at.timezone_type | String | The promo code timezone type ID.  
| created_at.timezone | String | The promo code creation timestamp timezone.
| created_by | Integer | The user ID that created the promo code.

```php
function getPromoCodes(string $domain, string $v2Ext): ApiResponse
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

$promoCodesController = $client->getPromoCodesController();
$apiResponse = $promoCodesController->getPromoCodes(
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


# Get Profile Promo Codes

Fetch a list of all promo codes attached to the coupon profile ID

**Response Data**\
Response parameters expected in promo code object contained within the `data` field **array**:

| Field | Data Type | Description
| --------------------------------------- | ------------ | -------------------------------------- |
| id | Integer | The promo code ID.
| use_count | Integer | The promo code usage count.
| code | String | The promo code.
| is_active | Integer Flag | The promo code active status.
| is_deleted | Integer Flag | The promo code deleted status.
| created_at | Object | Object that contains data pertaining to the promo code's creation.
| created_at.date | String | The promo code creation timestamp.  
| created_at.timezone_type | String | The promo code timezone type ID.  
| created_at.timezone | String | The promo code creation timestamp timezone.
| created_by | Integer | The user ID that created the promo code.

```php
function getProfilePromoCodes(string $domain, string $v2Ext, string $couponProfileId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `couponProfileId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$couponProfileId = 'coupon_profile_id4';

$promoCodesController = $client->getPromoCodesController();
$apiResponse = $promoCodesController->getProfilePromoCodes(
    $domain,
    $v2Ext,
    $couponProfileId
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


# Create Promo Code

Create a promo code

In this api you will receive an "id" in the response and then use this "id" in request data of "Update Coupon Profile" Api to add it into respective coupon profile.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| name | Required | \- | String | The promo code. |

```php
function createPromoCode(CreatePromoCodeRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreatePromoCodeRequest`](../../doc/models/create-promo-code-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = CreatePromoCodeRequestBuilder::init(
    'Example code'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$promoCodesController = $client->getPromoCodesController();
$apiResponse = $promoCodesController->createPromoCode(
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


# Delete Promo Code

Delete an existing promo code.

```php
function deletePromoCode(
    DeletePromoCodeRequest $body,
    string $domain,
    string $v2Ext,
    string $promoCodeId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeletePromoCodeRequest`](../../doc/models/delete-promo-code-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `promoCodeId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = DeletePromoCodeRequestBuilder::init(
    'Example code',
    '{{csrf}}'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$promoCodeId = 'promo_code_id8';

$promoCodesController = $client->getPromoCodesController();
$apiResponse = $promoCodesController->deletePromoCode(
    $body,
    $domain,
    $v2Ext,
    $promoCodeId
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

