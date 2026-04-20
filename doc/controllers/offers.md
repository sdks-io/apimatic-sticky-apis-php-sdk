# Offers

Below you will find methods related to Offers

```php
$offersController = $client->getOffersController();
```

## Class Name

`OffersController`

## Methods

* [Get Offer](../../doc/controllers/offers.md#get-offer)
* [Get All Offers](../../doc/controllers/offers.md#get-all-offers)
* [Update Offer](../../doc/controllers/offers.md#update-offer)
* [Create Offer](../../doc/controllers/offers.md#create-offer)
* [Delete Offer](../../doc/controllers/offers.md#delete-offer)


# Get Offer

Fetch a specific offer object by ID.

**Response Data**\
Response parameters expected in each response object contained within the `data` field **object**:

| Field | Data Type | Description |
| - | - | - |
| id | Integer | The offer ID.
| name | String | The offer name.  
| cycle_type_id | Integer | The cycle type ID.
| terminating_product_id | Integer | The terminating product ID.
| expire_cycles | Integer| Number of cycles for this offer.
| is_seasonal | Integer Flag | Specifies wether it is a seasonal offer.
| is_immutable | Integer Flag | Specifies wether ?  
| is_store | Integer Flag | - |
| is_available_on_syncable | Integer flag | Specifies wether ?
| type_id | Integer | The type ID.
| created_at.date | Date time | date time when the offer was created.
| created_at.timezone_type | Integer | timezone type where the offer was created.
| created_at.timezone | String | Name of the timezone where the offer was created.
| updated_at.date | Date time | date time when the offer was updated.
| updated_at.timezone_type | Integer | timezone type where the offer was updated.
| created_at.timezone | String | Name of the timezone where the offer was updated.
| is_archived | Integer Flag | Specifies wether the offer is archived.
| products | Array | List the product object associated with this offer.
| billing_models | Array | Billing models associated with this offer.
| billing_models.\*.id | Integer | The billing model ID.
| billing_models.\*.name | String |  The billing model name.
| billing_models.\*.created_at | Object | Creation date time and timezone.
| billing_models.\*.updated_at | Object | Last update date time and timezone.
| billing_models.\*.is_archived | Integer Flag | Specifies wether the billing model is archived.
| billing_models.\*.is_preserve_quantity | Integer Flag | Specifies wether the quantity is to be preserved.
| billing_models.\*.is_default | Integer Flag | Specifies if this is the default billing model.
| billing_models.\*.description | String | Billing model description.
| billing_models.\*.type | Object | Billing model type.
| billing_models.\*.type.id | Integer | Billing model type ID.
| billing_models.\*.type.name | String | Billing model type name.
| billing_models.\*.frequency | Integer | Billing model frequency.
| billing_models.\*.frequency_type_id | Integer | Billing model frequency type ID.
| billing_models.\*.discount | Integer | Billing model discount.  
| is_prepaid | Integer Flag | Specifies if it is a prepaid offer.
| is_series | Integer Flag | Specifies wether the offer is ???
| type.id | Integer | The type ID.
| type.name | String | The type name.
| type.active | Integer Flag | Specifies if type is active.
| type.smc_active | Integer Flag | Specifies if the System Module Control is active.
| cycle_type.id | Integer | The cycle type ID.
| cycle_type.name | String | The cycle type string.
| terminating_cycle_type.id | Integer | The terminating cycle type ID.
| terminating_cycle_type.name | String | The terminating cycle type name.
| terminating_cycle_type.description | String | The terminating cycle type description.
| prepaid_profile | - | - ???
| trial | Array | Trials associated with the offer.
| trial_workflows | Array | Trial workflows associated with the offer.
| cycle_products | Array | List of the associated seasonal products.
| seasonal_products | Array | List of the associated seasonal products.
| is_trial | Integer Flag | Specifies wether offer is a trial.
| terminating_product_name | String | Terminating product name.
| offer_billing_models | Array | List of all the offer billing models associated with offer.
| offer_billing_models.\*.id | Integer | The offer billing model ID.
| offer_billing_models.\*.name | String | The offer billing model name.
| offer_billing_models.\*.created_at | Object | Offer billing model creation date time and timezone.
| offer_billing_models.\*.updated_at | Object |  offer billing model last update date time and timezone.
| offer_billing_models.\*.is_archived | Integer Flag | Specifies wether the offer billing model is archived.
| offer_billing_models.\*.is_preserve_quantity | Integer Flag | Specifies wether the offer billing model preserves quantity.
| offer_billing_models.\*.is_default | Integer Flag | Specifies if this is the default offer billing model.
| offer_billing_models.\*.description | String | The offer billing model description.
| offer_billing_models.\*.type | Object | The offer billing model type
| offer_billing_models.\*.frequency | Integer | Offer billing model frequency.
| offer_billing_models.\*.frequency_type_id | Integer | Offer billing model frequency type ID.
| offer_billing_models.\*.discount | Integer | Offer billing model discount.
| terminating_cycle_product | Object | The terminating cycle product for the offer

```php
function getOffer(string $domain, string $v2Ext, string $offerId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `offerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetOffer`](../../doc/models/get-offer.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$offerId = 'offer_id6';

$offersController = $client->getOffersController();
$apiResponse = $offersController->getOffer(
    $domain,
    $v2Ext,
    $offerId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetOffer:';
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
    "id": 84,
    "name": "Custom Recur With Trial Then Stop",
    "template_id": 96,
    "cycle_type_id": 2,
    "created_by": 1,
    "updated_by": 1,
    "terminating_cycle_type_id": 1,
    "terminating_product_id": 0,
    "expire_cycles": 3,
    "trial_days": 1,
    "trial_price": "0.00",
    "delayed_billing_days": 0,
    "is_seasonal": 0,
    "delayed_billing_price": "0.00",
    "is_delayed_email_suppressed": 0,
    "created_at": {
      "date": "2019-05-02 07:02:51.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2019-05-10 09:18:51.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "is_archived": 0,
    "is_trial": 1,
    "is_trial_custom_price": 0,
    "is_delayed_billing": 0,
    "is_delayed_billing_custom_price": 0,
    "is_trial_custom_duration": 0,
    "products": [
      {
        "is_trial_allowed": 1,
        "id": 1,
        "name": "Flex Seal - Can",
        "is_bundle": 0,
        "is_custom_bundle": 0
      },
      {
        "is_trial_allowed": 1,
        "id": 2,
        "name": "Flex Seal - Bottle",
        "is_bundle": 0,
        "is_custom_bundle": 0
      },
      {
        "is_trial_allowed": 1,
        "id": 3,
        "name": "Flex Seal - 5 Gallon Bucket",
        "is_bundle": 0,
        "is_custom_bundle": 0
      },
      {
        "is_trial_allowed": 1,
        "id": 4,
        "name": "Flex Seal - Bundle PRODUCT PRICE",
        "is_bundle": 1,
        "is_custom_bundle": 1
      },
      {
        "is_trial_allowed": 1,
        "id": 6,
        "name": "Flex Seal - Large Bottle",
        "is_bundle": 0,
        "is_custom_bundle": 0
      }
    ],
    "billing_models": [
      {
        "id": 4,
        "name": "Every 15 Days",
        "expire_cycles": 0,
        "bill_by_type_id": 1,
        "bill_by_days": 15,
        "interval_day": 1,
        "interval_week": 1,
        "type_id": 0,
        "updated_by": 0,
        "created_by": 1,
        "buffer_days": 0,
        "created_at": {
          "date": "2018-04-16 07:21:03.000000",
          "timezone_type": 3,
          "timezone": "America/New_York"
        },
        "updated_at": null,
        "is_archived": 0,
        "is_preserve_quantity": 0
      }
    ]
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found | [`GetOfferNotFoundException`](../../doc/models/get-offer-not-found-exception.md) |


# Get All Offers

This method is used to get all available offers.

**Max Requests Per Minute**: 120

## Response Parameters

|Parameter|Type|Description|
|:-|-|-|
|id|int|This is the ID for the related offer.|
|name|string|This is the name of the related offer.|
|recurring_type|string|This parameter returns the type of recurring process that occurs. Can be Self Recurring or Custom Next Recurring.|
|trial_flag|int/bool|This parameter will only be present if there is a trial present on the order. Possible return values: 1 of 0.|
|cycle_count|int|This is the number of cycles related to the particular offer.|
|expiration|int/bool|If return value is 0 there is no expiration, if the return value is 1 the offer has an expiration.|
|terminating_cycle_type|int|This parameter will contain the ID of the related cycle type attached to the offer.|
|terminating_product_id|int|This is the ID of the last product on the billing cycle.|
|recurring_product_id|int|This is the ID of the recurring product tied to the related offer.|
|recurring_product_name|string|This is the name of the recurring product tied to the offer.|
|trial|json|Payload of the related trial info.|
|price|json|Nested within the trial parameter. Describes the trial price.|
|duration|json|Nested within the trial parameter. Describes the duration of the trial|
|products|json|Payload of products attached to the current offer. The key is the product_id and the value is the Product name|
|billing_models|json|Payload of the billing models attached to the offer. The key is the billing_model_id and the value is the Billing Model name|
|billing_models_detail|json|Array of payloads of the billing models attached to the offer.|

```php
function getAllOffers(string $domain, string $v2Ext): ApiResponse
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

$offersController = $client->getOffersController();
$apiResponse = $offersController->getAllOffers(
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


# Update Offer

```php
function updateOffer(
    UpdateOfferRequestUpdateOffer $body,
    string $domain,
    string $v2Ext,
    string $offerId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateOfferRequestUpdateOffer`](../../doc/models/update-offer-request-update-offer.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `offerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateOffer`](../../doc/models/update-offer.md).

## Example Usage

```php
$body = UpdateOfferRequestUpdateOfferBuilder::init(
    'Updated Prepaid 168998151',
    PrepaidBuilder::init(
        0
    )->build()
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$offerId = 'offer_id6';

$offersController = $client->getOffersController();
$apiResponse = $offersController->updateOffer(
    $body,
    $domain,
    $v2Ext,
    $offerId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateOffer:';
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
    "id": 21,
    "name": "Updated Prepaid 168998151",
    "template_id": 21,
    "cycle_type_id": 1,
    "expire_cycles": 0,
    "is_seasonal": 0,
    "created_at": {
      "date": "2019-10-17 09:34:42.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2019-10-17 12:28:23.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "is_archived": 0,
    "products": [
      {
        "is_trial_allowed": 1,
        "id": 11,
        "name": "Beauty Box 6",
        "is_bundle": 1,
        "is_custom_bundle": 1
      }
    ],
    "billing_models": [
      {
        "id": 3,
        "name": "Every 7 Days",
        "expire_cycles": 0,
        "buffer_days": 0,
        "created_at": {
          "date": "2019-04-29 15:14:41.000000",
          "timezone_type": 3,
          "timezone": "America/New_York"
        },
        "updated_at": {
          "date": "2019-05-14 14:30:09.000000",
          "timezone_type": 3,
          "timezone": "America/New_York"
        },
        "type": {
          "id": 1,
          "name": "Bill by cycle"
        },
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Primary Admin",
          "email": "developers@limelightcrm.com",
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
        "discount": null
      }
    ],
    "is_prepaid": 1,
    "type": {
      "id": 2,
      "name": "Prepaid"
    },
    "cycle_type": {
      "id": 1,
      "name": "Self Recurring"
    },
    "terminating_cycle_type": {
      "id": 2,
      "name": "Self recur",
      "description": "On the last cycle continue to recur to the most recent product on the subscription"
    },
    "prepaid_profile": {
      "is_subscription": 0,
      "is_cancel_immediate": 0,
      "is_refund_allowed": 1,
      "is_initial_shipping_on_restart": 0,
      "created_at": "2019-10-17 09:34:42",
      "updated_at": "2019-10-17 12:34:55",
      "terms": [
        {
          "cycles": 3,
          "discount_value": "10.00",
          "discount_type": {
            "id": 2,
            "name": "Amount"
          }
        },
        {
          "cycles": 5,
          "discount_value": "15.00",
          "discount_type": {
            "id": 1,
            "name": "Percent"
          }
        }
      ]
    },
    "trial": [],
    "cycle_products": null,
    "seasonal_products": null
  }
}
```


# Create Offer

Create a new offer

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| name | Required | \- | String | The offer name |
| billing_models | Required | \- | Array | Billing models associated with the offer |
| products | Optional | \- | Array | Products associated with the offer |
| recurring | Optional | \- | Object | Determines if it's a recurring offer and the cycles |
| is_trial | Optional | 0 | Integer Flag | Determines if it is a trial |
| trial | Optional | \- | Object | Describes the trial parameters for the offer |
| type_id | Conditionally Required | \- | Integer | This is a new parameter for all new offer types to use. Required if you didn't pass any other offers definitions. To get the full list of type IDs use `Get Offer Types` endpoint |

```php
function createOffer(CreateOfferRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateOfferRequest`](../../doc/models/create-offer-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreateStandardOffer`](../../doc/models/create-standard-offer.md).

## Example Usage

```php
$body = CreateOfferRequestBuilder::init(
    'Standard Offer',
    [
        BillingModelCreateOfferRequestBuilder::init(
            2
        )->build(),
        BillingModelCreateOfferRequestBuilder::init(
            3
        )->build(),
        BillingModelCreateOfferRequestBuilder::init(
            4
        )->build(),
        BillingModelCreateOfferRequestBuilder::init(
            5
        )->build(),
        BillingModelCreateOfferRequestBuilder::init(
            6
        )->build(),
        BillingModelCreateOfferRequestBuilder::init(
            7
        )->build(),
        BillingModelCreateOfferRequestBuilder::init(
            8
        )->build(),
        BillingModelCreateOfferRequestBuilder::init(
            9
        )->build()
    ],
    [
        ProductCreateOfferRequestBuilder::init(
            1
        )->build(),
        ProductCreateOfferRequestBuilder::init(
            2
        )->build(),
        ProductCreateOfferRequestBuilder::init(
            3
        )->build(),
        ProductCreateOfferRequestBuilder::init(
            4
        )->build(),
        ProductCreateOfferRequestBuilder::init(
            5
        )->build(),
        ProductCreateOfferRequestBuilder::init(
            6
        )->build(),
        ProductCreateOfferRequestBuilder::init(
            7
        )->build(),
        ProductCreateOfferRequestBuilder::init(
            8
        )->build(),
        ProductCreateOfferRequestBuilder::init(
            9
        )->build(),
        ProductCreateOfferRequestBuilder::init(
            10
        )->build()
    ],
    RecurringBuilder::init(
        5,
        1
    )->build(),
    1,
    TrialCreateOfferRequestBuilder::init(
        1,
        5,
        1,
        0,
        1,
        DelayedBillingBuilder::init(
            2,
            1,
            99.99,
            1
        )->build()
    )->build()
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$offersController = $client->getOffersController();
$apiResponse = $offersController->createOffer(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreateStandardOffer:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Delete Offer

Delete an existing offer.

```php
function deleteOffer(string $domain, string $v2Ext, string $offerId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `offerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteOffer`](../../doc/models/delete-offer.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$offerId = 'offer_id6';

$offersController = $client->getOffersController();
$apiResponse = $offersController->deleteOffer(
    $domain,
    $v2Ext,
    $offerId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteOffer:';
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

