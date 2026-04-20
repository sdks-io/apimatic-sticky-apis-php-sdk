# Billing Models

```php
$billingModelsController = $client->getBillingModelsController();
```

## Class Name

`BillingModelsController`

## Methods

* [Get Billing Models](../../doc/controllers/billing-models.md#get-billing-models)
* [Create Billing Model](../../doc/controllers/billing-models.md#create-billing-model)
* [Update Billing Model](../../doc/controllers/billing-models.md#update-billing-model)
* [Get Billing Model](../../doc/controllers/billing-models.md#get-billing-model)
* [Delete Billing Model](../../doc/controllers/billing-models.md#delete-billing-model)
* [Get Available Billing Models](../../doc/controllers/billing-models.md#get-available-billing-models)
* [Update Billing Model 1](../../doc/controllers/billing-models.md#update-billing-model-1)


# Get Billing Models

Fetch a list of saved billing models.

**Response Data**\
Response parameters expected in each billing model object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                               | Integer      | The billing model ID.                       |
| name                             | String       | The billing model name.                          |
| expire_cycles                    | Integer      | The number of cycles until billing model expires. |
| created_at                       | Object       | Contains details of when the billing model was created. |
| created_at.\*.date               | String       | A timestamp when the billing model was created. |
| created_at.\*.timezone_type      | Integer      | The timezone type number where the billing model was created. |
| created_at.\*.timezone           | String       | The name of the timezone where the billing model was created. |
| updated_at                       | Object       | Contains details of when the billing model was created |
| updated_at .\*.date              | String       | A timestamp when the billing model was updated. |
|updated_at.\*.timezone_type       | Integer      | The timezone type number where the billing model was updated. |
|updated_at.\*.timezone            | String       | The name of the timezone where the billing model was updated. |
| is_archived                      | Integer Flag | The billing model archived status.                       |
| is_preserve_quantity             | Integer Flag | The billing model status to preserve initial order quantity. |
| is_default                       | Integer Flag | The billing model default status.                       |
| week                             | Integer      | A number between 1 and 5 that represents the week in a month of next billing period. |
| day                              | Integer      | A number between 1 and 7 that represents the day of the week of next billing period. |
| days                             | Integer      | The number of days between the next billing period. |
| date                             | Integer      | The billing date of the month.A number between 1 and 31. |
| dates                            | Array        | A list of bill frequency dates |
| description                      | String       | A description of the billing model. |
| type                             | Object       | Contains details about billing model type |
| type.\*.id                       | Integer      | The billing model type ID.                       |
| type.\*.name                     | String       | The billing model type name.                     |
| frequency                        | Integer      | The number of billing periods within the frequency type. |
| frequency_type_id                | Integer      | A number that represents the frequency type. Either monthly or yearly. |
| cut_off_day                      | Integer      | The frequency type id. Alias to buffer_days |
| creator                          | Object       | Contains details of the billing model creator.                     |
| creator.\*.department_id         | Integer      | The department ID assigned to the billing model creator.             |
| creator.\*.is_active             | Integer Flag | The billing model creator active status.                            |
| creator.\*.name                  | String       | The billing model creator name. |
| creator.\*.email                 | String       | The billing model creator email address. |
| creator.\*.call_center_provider_id | Integer     | The call center provided ID who created the billing model. |
| updator                          | Object       | Contains details of the billing model updator |
| updator.\*.department_id         | Integer      | The department ID assigned to the billing model updator. |
| updator.\*.is_active             | Integer Flag | The billing model updator active status. |
| updator.\*.name                  | String       | The billing model updator name.|
| updator.\*.email                 | String       | The billing model updator email address. |
| updator.\*.call_center_provider_id | Integer    | The call center provided ID who updated the billing model. |

```php
function getBillingModels(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetBillingModels`](../../doc/models/get-billing-models.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$billingModelsController = $client->getBillingModelsController();
$apiResponse = $billingModelsController->getBillingModels(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetBillingModels:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Billing Model

Create a billing model.

**Request Data**\
Request parameters expected during this API call:

| Field                             | Requirement | Default | Data Type    | Description                            |
| --------------------------------- | -------- | --- | ------------ | -------------------------------------- |
| name                              | Required | - | String       | The billing model name. |
| type_id                           | Required | - | Integer      | The billing model type ID. See Get Types request.            |
| is_preserve_quantity              | Optional | 0 | Integer Flag | Allows the quantity purchased on initial order to apply to the subsequent recurring orders.           |
| week                              | Required with frequency type ID 3 | 0 | Integer        | A number between 1 and 5 that represents the week in a month of next billing period. |
| day                               | Required with frequency type ID 3 | 0 | Integer        | A number between 1 and 7 that represents the day of the week of next billing period. |
| days                              | Required with frequency type ID 1 | 0 | Integer        | The number of days between the next billing period. Subscription will bill every N days. |
| date                              | Required with frequency type ID 2 | 0 | Integer        | The billing date of the month. A number between 1 and 31. Subscription will bill on the Nth day of each month.|
| dates                             | Required with frequency type ID 4 | 0 | Array        | A list of specific billing dates.  |
| frequency                         | Required with frequency type ID 5 | 0 | Integer        | The number of billing periods relative to day of purchase. |
| frequency_type_id                 | Required with frequency type ID 5 | 0 | Integer        | A number that represents the frequency type. See Get Frequency Types request. |
| buffer_days                       | Optional with frequency type ID 4 | 0 | Integer       | If you provide a value for this field, the system will look to see if the transaction date is equal or less than the buffer days, if so the next upcoming rebill date will be skipped.|

```php
function createBillingModel(CreateBillingModelRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateBillingModelRequest`](../../doc/models/create-billing-model-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`BillByCycle`](../../doc/models/bill-by-cycle.md).

## Example Usage

```php
$body = CreateBillingModelRequestBuilder::init(
    'Bill By Relative Day',
    5,
    1,
    2
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$billingModelsController = $client->getBillingModelsController();
$apiResponse = $billingModelsController->createBillingModel(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'BillByCycle:';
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
    "id": 59,
    "name": "Bill By Cycle",
    "expire_cycles": 0,
    "buffer_days": 0,
    "created_at": {
      "date": "2019-10-25 15:10:47.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2019-10-25 15:10:47.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "is_archived": 0,
    "is_preserve_quantity": 0,
    "is_default": null,
    "week": 0,
    "day": 0,
    "days": 15,
    "date": 15,
    "dates": [],
    "description": "Bills every 15 days",
    "type": {
      "id": 1,
      "name": "Bill by cycle"
    },
    "creator": {
      "department_id": 0,
      "id": 999998,
      "is_active": 1,
      "name": "Lime Light CRM API",
      "email": "admin@limelightcrm.com",
      "call_center_provider_id": 0
    },
    "updator": null
  }
}
```


# Update Billing Model

Update a billing model.

**Request Data**\
Additional request parameters available after the billing model is created:

| Field                             | Requirement | Default | Data Type    | Description                            |
| --------------------------------- | -------- | --- | ------------ | -------------------------------------- |
| is_archived                       | Optional | - | Integer Flag   | The billing model archived status. |
| is_default                        | Optional | - | Integer Flag   | The billing model default. |

```php
function updateBillingModel(
    UpdateBillingModelRequest $body,
    string $domain,
    string $v2Ext,
    string $billingModelId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateBillingModelRequest`](../../doc/models/update-billing-model-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `billingModelId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateBillingModel`](../../doc/models/update-billing-model.md).

## Example Usage

```php
$body = UpdateBillingModelRequestBuilder::init(
    'Updated Name'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$billingModelId = 'billing_model_id6';

$billingModelsController = $client->getBillingModelsController();
$apiResponse = $billingModelsController->updateBillingModel(
    $body,
    $domain,
    $v2Ext,
    $billingModelId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateBillingModel:';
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
    "id": 22,
    "name": "Updated Name",
    "created_at": {
      "date": "2018-04-20 16:01:36",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2021-08-17 10:11:59",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "is_archived": 0,
    "is_preserve_quantity": 1,
    "is_default": null,
    "date": 15,
    "description": "Bills on the 15th day of the month",
    "type": {
      "id": 2,
      "name": "Bill by date"
    },
    "frequency": 1,
    "frequency_type_id": 1,
    "creator": {
      "department_id": 3,
      "timezone": "America/New_York",
      "id": 2,
      "is_active": 1,
      "name": "Senior Developer",
      "email": "developers@sticky.io",
      "call_center_provider_id": 0
    },
    "updator": {
      "department_id": 20,
      "timezone": "America/New_York",
      "id": 1000035,
      "is_active": 1,
      "name": "ADmin",
      "email": "admin@testing.com",
      "call_center_provider_id": 0
    }
  }
}
```


# Get Billing Model

```php
function getBillingModel(string $domain, string $v2Ext, string $billingModelId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `billingModelId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetBillingModel`](../../doc/models/get-billing-model.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$billingModelId = 'billing_model_id6';

$billingModelsController = $client->getBillingModelsController();
$apiResponse = $billingModelsController->getBillingModel(
    $domain,
    $v2Ext,
    $billingModelId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetBillingModel:';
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
    "id": 5,
    "name": "First Sunday",
    "expire_cycles": 0,
    "buffer_days": 0,
    "created_at": {
      "date": "2019-04-29 15:15:01.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2019-05-14 14:31:22.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "is_archived": 0,
    "is_preserve_quantity": 1,
    "is_default": null,
    "week": 1,
    "day": 1,
    "days": 0,
    "date": 0,
    "dates": [],
    "description": "Bills on the First Sunday of the month",
    "type": {
      "id": 3,
      "name": "Bill by day"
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
    }
  }
}
```


# Delete Billing Model

```php
function deleteBillingModel(string $domain, string $v2Ext, string $billingModelId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `billingModelId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$billingModelId = 'billing_model_id6';

$billingModelsController = $client->getBillingModelsController();
$apiResponse = $billingModelsController->deleteBillingModel(
    $domain,
    $v2Ext,
    $billingModelId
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


# Get Available Billing Models

Get billing model options for a subscription.

**Response Data**\
Response parameters expected in each trial workflow object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                               | Integer      | The Billing Model Option ID.                       |
| name                               | String      | The Billing Model Option name.                       |
| buffer_days                               | Integer      | The Billing Model Option buffer days.                       |
| created_at                             | Object       | Object that contains data pertaining to the Billing Model Option creation date.                          |
| created_at.date                             | String       | The Billing Model Option date timestamp.
.                          |
| created_at.timezone_type                             | String       | The Billing Model Option timezone identifier.                          |
| created_at.timezone                             | String       | The Billing Model Option recurring date timestamp timezone.                          |
| updated_at                             | Object       | Object that contains data pertaining to the Billing Model Option update date.                          |
| updated_at.date                             | String       | The Billing Model Option update date timestamp.
.                          |
| updated_at.timezone_type                             | String       | The Billing Model Option timezone identifier.                          |
| updated_at.timezone                             | String       | The Billing Model Option recurring date timestamp timezone.                          |
| is_preserve_quantity                               | Boolean      | Determines if the quantity should be preserved or not.                       |
| type                               | Object      | Object containing Billing Model Option data.                       |
| type.id                               | Integer      | The Billing Model Option type ID.                       |
| type.name                               | String      | The Billing Model Option type name.                       |
| creator                               | Object      | 	Object that contains data pertaining to the  user that created the Billing Model.                       |
| creator.department_id                               | Integer      | 		Department ID associated with the admin user.                       |
| creator.timezone                               | String      | 	The admin user timezone.
|
| creator.id                               | Integer      | 	The user active status.
|
| creator.is_active                               | Boolean      | 	The admin user active status.                       |
| creator.name                               | String      | 	The user name.                       |
| creator.email                               | String      | 	The user email.                       |
| creator.call_center_provider_id                               | Integer      | 	The call center provider ID associated with the user.                       |
| updator                               | Object      | 	Object that contains data pertaining to the  user that updated the Billing Model.                       |
| updator.department_id                               | Integer      | 		Department ID associated with the admin user.                       |
| updator.timezone                               | String      | 	The admin user timezone.
|
| updator.id                               | Integer      | 	The user active status.
|
| updator.is_active                               | Boolean      | 	The admin user active status.                       |
| updator.name                               | String      | 	The user name.                       |
| updator.email                               | String      | 	The user email.                       |
| updator.call_center_provider_id                               | Integer      | 	The call center provider ID associated with the user.                       |

```php
function getAvailableBillingModels(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetAvailableBillingModels`](../../doc/models/get-available-billing-models.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$billingModelsController = $client->getBillingModelsController();
$apiResponse = $billingModelsController->getAvailableBillingModels(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetAvailableBillingModels:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Not Found | [`GetAvailableBillingModelsInvalidSubscriptionIdException`](../../doc/models/get-available-billing-models-invalid-subscription-id-exception.md) |
| 422 | Unprocessable Entity | [`GetAvailableBillingModelsNutraException`](../../doc/models/get-available-billing-models-nutra-exception.md) |


# Update Billing Model 1

Updates the billing model for the order subscription ID.

**Request Data**\
Request parameters expected during this API call:

| Field                             | Requirement | Default | Data Type    | Description                            |
| --------------------------------- | -------- | --- | ------------ | -------------------------------------- |
| billing_model_id                              | Required | - | Integer       | The new Billing Model ID.

```php
function updateBillingModel1(
    UpdateBillingModelRequestUpdateBillingModel $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateBillingModelRequestUpdateBillingModel`](../../doc/models/update-billing-model-request-update-billing-model.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateBillingModelUpdateBillingModel`](../../doc/models/update-billing-model-update-billing-model.md).

## Example Usage

```php
$body = UpdateBillingModelRequestUpdateBillingModelBuilder::init(
    5
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$billingModelsController = $client->getBillingModelsController();
$apiResponse = $billingModelsController->updateBillingModel1(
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
    echo 'UpdateBillingModelUpdateBillingModel:';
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
| 404 | Not Found | [`UpdateBillingModelInvalidSubscriptionIdException`](../../doc/models/update-billing-model-invalid-subscription-id-exception.md) |
| 422 | Unprocessable Entity | [`UpdateBillingModelNotOnOfferException`](../../doc/models/update-billing-model-not-on-offer-exception.md) |

