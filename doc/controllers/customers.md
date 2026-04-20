# Customers

```php
$customersController = $client->getCustomersController();
```

## Class Name

`CustomersController`

## Methods

* [Get Customer Custom Fields](../../doc/controllers/customers.md#get-customer-custom-fields)
* [Add Custom Field Values](../../doc/controllers/customers.md#add-custom-field-values)
* [Update Custom Field Values](../../doc/controllers/customers.md#update-custom-field-values)
* [Delete Custom Field Values](../../doc/controllers/customers.md#delete-custom-field-values)
* [Get Customer Interests](../../doc/controllers/customers.md#get-customer-interests)
* [Get Customer Subscriptions](../../doc/controllers/customers.md#get-customer-subscriptions)
* [Create Customer Interest](../../doc/controllers/customers.md#create-customer-interest)
* [Update Customer](../../doc/controllers/customers.md#update-customer)


# Get Customer Custom Fields

Fetch a list of all custom fields created for customers

**Response Data**\
Response parameters expected in custom field object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The custom field ID.
| field_type_id | Integer | The custom field's field type ID.
| name | String | The custom field name.
| token_key | String | The custom field email token field.
| is_multi | Integer Flag | Allow for multiple options to be selected.
| options | Array | Array of option objects associated with the custom field.
| options.\*.id | Integer | The option ID.
| options.\*.value | String | The option value.
| type_id | Integer | The custom field's type ID.

```php
function getCustomerCustomFields(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetCustomerCustomFields`](../../doc/models/get-customer-custom-fields.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customersController = $client->getCustomersController();
$apiResponse = $customersController->getCustomerCustomFields(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetCustomerCustomFields:';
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
      "id": 7,
      "field_type_id": 5,
      "name": "Favorite Color",
      "token_key": "favorite_color",
      "is_multi": 0,
      "options": [
        {
          "id": 8,
          "value": "Red"
        },
        {
          "id": 9,
          "value": "Blue"
        },
        {
          "id": 10,
          "value": "Green"
        }
      ],
      "type_id": 13
    },
    {
      "id": 9,
      "field_type_id": 2,
      "name": "Household Income",
      "token_key": "household_income",
      "is_multi": 0,
      "options": [],
      "type_id": 13
    },
    {
      "id": 10,
      "field_type_id": 5,
      "name": "Favorite Colors",
      "token_key": "favorite_colors",
      "is_multi": 1,
      "options": [
        {
          "id": 14,
          "value": "Blue"
        },
        {
          "id": 15,
          "value": "Yellow"
        },
        {
          "id": 16,
          "value": "Green"
        },
        {
          "id": 17,
          "value": "Red"
        }
      ],
      "type_id": 13
    }
  ],
  "first_page_url": "http://dnvbdemo.limelightcrm.com/api/v2/custom_fields/customers?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://dnvbdemo.limelightcrm.com/api/v2/custom_fields/customers?page=1",
  "next_page_url": null,
  "path": "http://dnvbdemo.limelightcrm.com/api/v2/custom_fields/customers",
  "per_page": 100,
  "prev_page_url": null,
  "to": 3,
  "total": 3
}
```


# Add Custom Field Values

Attach an existing customer's custom fields and assign values for them to the customer.

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| custom_fields | Required | - | Array | Array of custom fields.
| custom_fields.\*.id | Required | - | Integer | The custom field ID.
| custom_fields.\*.value | Required | - | String | The custom field desired value.

```php
function addCustomFieldValues(
    AddCustomFieldValuesRequest $body,
    string $domain,
    string $v2Ext,
    string $customerId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddCustomFieldValuesRequest`](../../doc/models/add-custom-field-values-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddCustomFieldValues`](../../doc/models/add-custom-field-values.md).

## Example Usage

```php
$body = AddCustomFieldValuesRequestBuilder::init(
    [
        CustomFieldAddCustomFieldValuesRequestBuilder::init(
            161,
            'Manchester City'
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customerId = 'customer_id8';

$customersController = $client->getCustomersController();
$apiResponse = $customersController->addCustomFieldValues(
    $body,
    $domain,
    $v2Ext,
    $customerId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AddCustomFieldValues:';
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


# Update Custom Field Values

Update custom fields list that attached to the customer.

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| custom_fields | Required | - | Array | Array of custom fields.
| custom_fields.\*.id | Required | - | Integer | The custom field ID.
| custom_fields.\*.value | Required | - | String | The custom field desired value.

```php
function updateCustomFieldValues(
    UpdateCustomFieldValuesRequest $body,
    string $domain,
    string $v2Ext,
    string $customerId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateCustomFieldValuesRequest`](../../doc/models/update-custom-field-values-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateCustomFieldValues`](../../doc/models/update-custom-field-values.md).

## Example Usage

```php
$body = UpdateCustomFieldValuesRequestBuilder::init(
    [
        CustomFieldUpdateCustomFieldValuesRequestBuilder::init(
            161,
            'Machester City FC'
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customerId = 'customer_id8';

$customersController = $client->getCustomersController();
$apiResponse = $customersController->updateCustomFieldValues(
    $body,
    $domain,
    $v2Ext,
    $customerId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateCustomFieldValues:';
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


# Delete Custom Field Values

Delete an existing custom field from the list attached to the customer

```php
function deleteCustomFieldValues(
    string $domain,
    string $v2Ext,
    string $customerId,
    string $customFieldId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customerId` | `string` | Template, Required | - |
| `customFieldId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteCustomFieldValues`](../../doc/models/delete-custom-field-values.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customerId = 'customer_id8';

$customFieldId = 'custom_field_id2';

$customersController = $client->getCustomersController();
$apiResponse = $customersController->deleteCustomFieldValues(
    $domain,
    $v2Ext,
    $customerId,
    $customFieldId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteCustomFieldValues:';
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


# Get Customer Interests

```php
function getCustomerInterests(string $domain, string $v2Ext, string $customerId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customerId = 'customer_id8';

$customersController = $client->getCustomersController();
$apiResponse = $customersController->getCustomerInterests(
    $domain,
    $v2Ext,
    $customerId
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


# Get Customer Subscriptions

This method is used to get subscriptions for a given customer using the customer_id.

**Max Requests Per Minute**: 120

## Request Parameters

|Parameter|Required|Type|Description|Example|
|:-|-|-|-|-|
|`search[is_recurring]`|optional|Boolean|Search only for subscriptions that are recurring, or not recurring|1|
|`search[is_archived]`|optional|Boolean|Search only for subscriptions that are archived, or not archived|0|
|`search[is_hold]`|optional|Boolean|Search only for subscriptions that are on hold, or not on hold|0|
|`search[recur_at]`|optional|JSON Object|Search only for subscriptions with the specified `recur_at` date. A date range is also accepted by passing a JSON object with a `start` and `end` tag.|`{"start": "2021-06-05, "end": "2021-06-06"}`|
|`search[next_product_id]`|optional|Integer|Search only for subscriptions with the specified `next_product_id`|4|
|`search[billing_model_id]`|optional|Integer|Search only for subscriptions with the specified `billing_model_id`|7|

## Response Parameters

|Parameter|Description|
|:-|-|
|`data`|Data object containing customer subscriptions to match request|
|`response_code`|See [Code Definitions](#2266962e-ffc8-46b1-a6ad-f0f02e6f30d9) for definitions|

```php
function getCustomerSubscriptions(
    int $searchIsRecurring,
    int $searchIsArchived,
    int $searchIsHold,
    string $searchRecurAt,
    int $searchNextProductId,
    int $searchBillingModelId,
    string $domain,
    string $v2Ext,
    string $customerId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `searchIsRecurring` | `int` | Query, Required | - |
| `searchIsArchived` | `int` | Query, Required | - |
| `searchIsHold` | `int` | Query, Required | - |
| `searchRecurAt` | `string` | Query, Required | - |
| `searchNextProductId` | `int` | Query, Required | - |
| `searchBillingModelId` | `int` | Query, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetCustomerSubscriptions`](../../doc/models/get-customer-subscriptions.md).

## Example Usage

```php
$searchIsRecurring = Liquid error: Value cannot be null. (Parameter 'key');

$searchIsArchived = Liquid error: Value cannot be null. (Parameter 'key');

$searchIsHold = Liquid error: Value cannot be null. (Parameter 'key');

$searchRecurAt = Liquid error: Value cannot be null. (Parameter 'key');

$searchNextProductId = Liquid error: Value cannot be null. (Parameter 'key');

$searchBillingModelId = Liquid error: Value cannot be null. (Parameter 'key');

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customerId = 'customer_id8';

$customersController = $client->getCustomersController();
$apiResponse = $customersController->getCustomerSubscriptions(
    $searchIsRecurring,
    $searchIsArchived,
    $searchIsHold,
    $searchRecurAt,
    $searchNextProductId,
    $searchBillingModelId,
    $domain,
    $v2Ext,
    $customerId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetCustomerSubscriptions:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Create Customer Interest

```php
function createCustomerInterest(
    CreateCustomerInterestRequest $body,
    string $domain,
    string $v2Ext,
    string $customerId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCustomerInterestRequest`](../../doc/models/create-customer-interest-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = CreateCustomerInterestRequestBuilder::init(
    'product',
    148
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customerId = 'customer_id8';

$customersController = $client->getCustomersController();
$apiResponse = $customersController->createCustomerInterest(
    $body,
    $domain,
    $v2Ext,
    $customerId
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


# Update Customer

This method is used to update an existing customer record that match an ID provided in the API endpoint.

These fields values of a customer record can be updated with this API.  
'dob', 'gender', 'first_name', 'last_name', 'nick_name', 'email', 'phone', 'tax_exemption', 'custom_fields'

In response you will get: A status of request for customer pre-defined fields and a status of custom fields along with customer and custom fields object.

See the reqeuest parameters definition for customer record update.

| Request Params | Example Values | Data Format | Comments |
| --- | --- | --- | --- |
| `first_name` | John | string | First name of the customer to update |
| `last_name` | Doe | string | Last name of the customer to update |
| `gender` | m | string | Gender of the customer:  <br>m = Male  <br>f = Female  <br>o = Other |
| `dob` | 1986-12-22 | date string | Date of birth of the customer in date string |
| `nick_name` | John | string | Nick name of the customer |
| `custom_fields` | \[  <br>{  <br>id: 1,  <br>value: my own field  <br>}  <br>\] | object | Depends on Custom Fields section. Pass JSON object of custom fields in request. |
| `phone` | 8135551212 | string | Phone number |
| `email` | [johndoe@test.com](https://mailto:johndoe@test.com) | string | Email address |

```php
function updateCustomer(
    UpdateCustomerRequest $body,
    string $domain,
    string $v2Ext,
    string $customerId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateCustomerRequest`](../../doc/models/update-customer-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customerId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateCustomerRequestBuilder::init(
    '1982-02-09',
    'm',
    'email11@ok.com',
    '8135551212',
    'Updated',
    'Customer',
    'updateddoe',
    '2',
    [
        CustomFieldUpdateCustomerRequestBuilder::init(
            1,
            'Manchester City'
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customerId = 'customer_id8';

$customersController = $client->getCustomersController();
$apiResponse = $customersController->updateCustomer(
    $body,
    $domain,
    $v2Ext,
    $customerId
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

