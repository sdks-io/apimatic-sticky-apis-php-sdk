# Configurations

Below you will find methods for Offer Configurations

```php
$configurationsController = $client->getConfigurationsController();
```

## Class Name

`ConfigurationsController`

## Methods

* [Delete Configuration](../../doc/controllers/configurations.md#delete-configuration)
* [Update Configuration](../../doc/controllers/configurations.md#update-configuration)
* [Create Configuration](../../doc/controllers/configurations.md#create-configuration)
* [Get Configuration](../../doc/controllers/configurations.md#get-configuration)
* [Get Configurations](../../doc/controllers/configurations.md#get-configurations)


# Delete Configuration

Delete an existing offer configuration.

```php
function deleteConfiguration(
    string $domain,
    string $v2Ext,
    string $offerId,
    string $offerConfigurationId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `offerId` | `string` | Template, Required | - |
| `offerConfigurationId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteConfiguration`](../../doc/models/delete-configuration.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$offerId = 'offer_id6';

$offerConfigurationId = 'offer_configuration_id4';

$configurationsController = $client->getConfigurationsController();
$apiResponse = $configurationsController->deleteConfiguration(
    $domain,
    $v2Ext,
    $offerId,
    $offerConfigurationId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteConfiguration:';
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


# Update Configuration

Update an existing offer configuration.

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| name | Required | - | String | The configuration name. Accepted values are strings length between 1-255
| billing_model_id | Optional | - | Integer | The billing model ID for the offer configuration.
| product_id | Optional | - | Integer | The product ID for the offer configuration.
| default_quantity | Optional | - | Integer | Default quantity for the product.
| price | Optional| - | Float | Price for the product
| trial_product_id | Optional | - | Integer | The Trial Product ID.
| is_upsell | Optional | - | Integer flag | Specifies wether or not it is an upsell
| step_number | Optional | - | Integer | The step number in which the offer configuration will be applied

```php
function updateConfiguration(
    UpdateConfigurationRequest $body,
    string $domain,
    string $v2Ext,
    string $offerId,
    string $offerConfigurationId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateConfigurationRequest`](../../doc/models/update-configuration-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `offerId` | `string` | Template, Required | - |
| `offerConfigurationId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateConfiguration`](../../doc/models/update-configuration.md).

## Example Usage

```php
$body = UpdateConfigurationRequestBuilder::init(
    'updated name'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$offerId = 'offer_id6';

$offerConfigurationId = 'offer_configuration_id4';

$configurationsController = $client->getConfigurationsController();
$apiResponse = $configurationsController->updateConfiguration(
    $body,
    $domain,
    $v2Ext,
    $offerId,
    $offerConfigurationId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateConfiguration:';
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
    "id": 3,
    "name": "updated name",
    "default_quantity": 1,
    "price": "9.9900",
    "is_upsell": 1,
    "step_number": 3,
    "created_by": 2,
    "updated_by": 2,
    "created_at": "2019-05-09 14:00:31",
    "updated_at": "2019-05-09 14:12:38",
    "billing_model": {
      "id": 4,
      "name": "Every 15 Days",
      "expire_cycles": 0,
      "bill_by_type_id": 1,
      "bill_by_days": 15,
      "interval_day": 1,
      "interval_week": 1,
      "preserve_quantity": 0,
      "type_id": 0,
      "updated_by": 0,
      "created_by": 1,
      "update_in": null,
      "date_in": "2018-04-16 07:21:03",
      "buffer_days": 0
    },
    "product": {
      "id": 1,
      "name": "Flex Seal - Can"
    },
    "trial_product": {
      "id": 3,
      "name": "Flex Seal - 5 Gallon Bucket"
    }
  }
}
```


# Create Configuration

Create a new offer configuration.

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| name | Required | - | String | The configuration name. Accepted values are strings length between 1-255
| billing_model_id | Optional | - | Integer | The billing model ID for the offer configuration.
| product_id | Optional | - | Integer | The product ID for the offer configuration.
| default_quantity | Optional | - | Integer | Default quantity for the product.
| price | Optional| - | Float | Price for the product
| is_upsell | Optional | - | Integer flag | Specifies wether or not it is an upsell
| step_number | Optional | - | Integer | The step number in which the offer configuration will be applied

```php
function createConfiguration(
    CreateConfigurationRequest $body,
    string $domain,
    string $v2Ext,
    string $offerId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateConfigurationRequest`](../../doc/models/create-configuration-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `offerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreateConfiguration`](../../doc/models/create-configuration.md).

## Example Usage

```php
$body = CreateConfigurationRequestBuilder::init(
    'Laundry Package #1',
    4,
    103,
    1,
    59.99,
    0,
    2,
    [
        ChildCreateConfigurationRequestBuilder::init(
            'Dryer Sheets',
            2,
            103,
            1,
            7.99,
            0,
            1,
            3
        )->build(),
        ChildCreateConfigurationRequestBuilder::init(
            'Laundry Pods 12 Pack',
            361,
            104,
            2,
            9.99,
            1,
            1,
            4
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$offerId = 'offer_id6';

$configurationsController = $client->getConfigurationsController();
$apiResponse = $configurationsController->createConfiguration(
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
    echo 'CreateConfiguration:';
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
    "name": "name",
    "default_quantity": 1,
    "price": 9.99,
    "is_upsell": 1,
    "step_number": 3,
    "created_by": 2,
    "id": 1,
    "billing_model": {
      "id": 4,
      "name": "Every 15 Days",
      "expire_cycles": 0,
      "bill_by_type_id": 1,
      "bill_by_days": 15,
      "interval_day": 1,
      "interval_week": 1,
      "preserve_quantity": 0,
      "type_id": 0,
      "updated_by": 0,
      "created_by": 1,
      "update_in": null,
      "date_in": "2018-04-16 07:21:03",
      "buffer_days": 0
    },
    "product": {
      "id": 1,
      "name": "Flex Seal - Can"
    },
    "trial_product": {
      "id": 3,
      "name": "Flex Seal - 5 Gallon Bucket"
    }
  }
}
```


# Get Configuration

Fetch a specific offer configuration object by ID.

**Response Data**\
Response parameters expected in the configuration object contained within the data field **object**:

| Field | Data Type | Description |
| - | - | - |
| id | Integer | The configuration ID.
| name | String | The configuration name.
| default_quantity | Integer | Default quantity for the configuration
| price | Float | Price for the configuration
| is_upsell | Integer flag | Specifies wether or not it is an upsell
| step_number | Integer | The step number in which the offer configuration will be applied

```php
function getConfiguration(
    string $domain,
    string $v2Ext,
    string $offerId,
    string $offerConfigurationId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `offerId` | `string` | Template, Required | - |
| `offerConfigurationId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetConfiguration`](../../doc/models/get-configuration.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$offerId = 'offer_id6';

$offerConfigurationId = 'offer_configuration_id4';

$configurationsController = $client->getConfigurationsController();
$apiResponse = $configurationsController->getConfiguration(
    $domain,
    $v2Ext,
    $offerId,
    $offerConfigurationId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetConfiguration:';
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
    "id": 39,
    "name": "name",
    "default_quantity": 1,
    "price": "9.9900",
    "is_upsell": 1,
    "step_number": 3,
    "created_by": 2,
    "updated_by": null,
    "created_at": {
      "date": "2019-05-20 12:04:45.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2019-05-20 12:04:45.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "billing_model": {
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
    },
    "product": {
      "id": 1,
      "name": "Flex Seal - Can"
    },
    "trial_product": {
      "id": 3,
      "name": "Flex Seal - 5 Gallon Bucket"
    },
    "creator": {
      "department_id": 3,
      "id": 2,
      "is_active": 1,
      "name": "Senior Developer",
      "email": "developers@limelightcrm.com",
      "call_center_provider_id": 0
    },
    "updator": null
  }
}
```


# Get Configurations

Returns a list of all the offer configuration objects.

**Response Data**\
Response parameters expected in the configuration object contained within the data field **array**:

| Field | Data Type | Description |
| - | - | - |
| id | Integer | The configuration ID.
| name | String | The configuration name.
| default_quantity | Integer | Default quantity for the configuration
| price | Float | Price for the configuration
| is_upsell | Integer flag | Specifies wether or not it is an upsell
| step_number | Integer | The step number in which the offer configuration will be applied

```php
function getConfigurations(string $domain, string $v2Ext, string $offerId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `offerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetConfigurations`](../../doc/models/get-configurations.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$offerId = 'offer_id6';

$configurationsController = $client->getConfigurationsController();
$apiResponse = $configurationsController->getConfigurations(
    $domain,
    $v2Ext,
    $offerId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetConfigurations:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

