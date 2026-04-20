# Custom Fields

```php
$customFieldsController = $client->getCustomFieldsController();
```

## Class Name

`CustomFieldsController`

## Methods

* [Get All Custom Fields](../../doc/controllers/custom-fields.md#get-all-custom-fields)
* [Get Single Custom Field](../../doc/controllers/custom-fields.md#get-single-custom-field)
* [Update Custom Field](../../doc/controllers/custom-fields.md#update-custom-field)
* [Create Custom Field](../../doc/controllers/custom-fields.md#create-custom-field)
* [Get Types](../../doc/controllers/custom-fields.md#get-types)
* [Get Field Types](../../doc/controllers/custom-fields.md#get-field-types)
* [Get Options for Custom Field](../../doc/controllers/custom-fields.md#get-options-for-custom-field)
* [Add Option to Custom Field](../../doc/controllers/custom-fields.md#add-option-to-custom-field)
* [Delete Custom Field](../../doc/controllers/custom-fields.md#delete-custom-field)
* [Delete Option from Custom Field](../../doc/controllers/custom-fields.md#delete-option-from-custom-field)
* [Add Custom Field Values](../../doc/controllers/custom-fields.md#add-custom-field-values)
* [Update Custom Field Values](../../doc/controllers/custom-fields.md#update-custom-field-values)
* [Delete Custom Field Values](../../doc/controllers/custom-fields.md#delete-custom-field-values)
* [Get Order Custom Fields](../../doc/controllers/custom-fields.md#get-order-custom-fields)


# Get All Custom Fields

Fetch a list of all custom fields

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
function getAllCustomFields(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetSingleCustomField`](../../doc/models/get-single-custom-field.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->getAllCustomFields(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetSingleCustomField:';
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
    "id": 7,
    "field_type_id": 5,
    "name": "Color",
    "is_multi": 1,
    "options": [
      {
        "id": 1,
        "value": "Blue"
      },
      {
        "id": 2,
        "value": "Green"
      },
      {
        "id": 3,
        "value": "Red"
      }
    ]
  }
}
```


# Get Single Custom Field

Fetch a single coupon profile

**Response Data**\
Response parameters expected in custom field object contained within the `data` field **object**:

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
function getSingleCustomField(string $domain, string $v2Ext, string $customFieldId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customFieldId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetSingleCustomField`](../../doc/models/get-single-custom-field.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customFieldId = 'custom_field_id2';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->getSingleCustomField(
    $domain,
    $v2Ext,
    $customFieldId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetSingleCustomField:';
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
    "id": 7,
    "field_type_id": 5,
    "name": "Color",
    "is_multi": 1,
    "options": [
      {
        "id": 1,
        "value": "Blue"
      },
      {
        "id": 2,
        "value": "Green"
      },
      {
        "id": 3,
        "value": "Red"
      }
    ]
  }
}
```


# Update Custom Field

Update an existing custom field.

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| name | Required | - | String | The custom field name. Accepted values are letters, numbers, spaces, underscores, and dashes.
| options | Required Sometimes | - | Array | Array of option objects associated with the custom field.  Required if field type is Enumeration.
| options.\* | Optional | - | String | The option name.

```php
function updateCustomField(
    string $platformKey,
    UpdateCustomFieldRequest $body,
    string $domain,
    string $v2Ext,
    string $customFieldId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `platformKey` | `string` | Header, Required | - |
| `body` | [`UpdateCustomFieldRequest`](../../doc/models/update-custom-field-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customFieldId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateCustomField`](../../doc/models/update-custom-field.md).

## Example Usage

```php
$platformKey = '80f4ff8b-c641-11e8-ab90-12f0b4779fbe';

$body = UpdateCustomFieldRequestBuilder::init(
    'Updated Name',
    [
        'Green',
        'Blue',
        'Red'
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customFieldId = 'custom_field_id2';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->updateCustomField(
    $platformKey,
    $body,
    $domain,
    $v2Ext,
    $customFieldId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateCustomField:';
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
    "id": 31,
    "field_type_id": 5,
    "name": "Updated Name",
    "is_multi": 1,
    "options": [
      {
        "id": 21,
        "value": "Blue"
      },
      {
        "id": 22,
        "value": "Green"
      },
      {
        "id": 82,
        "value": "Pink"
      }
    ],
    "type_id": 3,
    "values": []
  }
}
```


# Create Custom Field

Create a new custom field

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| id | Required | - | Integer | The custom field ID.
| field_type_id | Required | - | Integer | The custom field's field type ID.  (relates to input type: text, multi, date, range, etc.)
| name | Required | - | String | The custom field display name. Max length of 100 Characters. Accepted values are letters, numbers, spaces, underscores, and dashes. The name must start with a letter.
| token_key | Required | - | String | The custom field email token field. Token key to reference the custom field in email templates. Max length of 100 Characters. Can be a combination of letters, numbers, underscores and dashes. The token_key must start with a letter. Once created, the token_key can not be edited/updated
| is_multi | Required | - | Integer Flag | Allow for multiple options to be selected.
| options | Required Sometimes | - | Array | Array of options associated with the custom field. Required if field type is `Enumeration`.
| options.\* | Required | - | String | The option name.
| type_id | Required | - | Integer | The custom field's type ID. Relates to the entity type. ie 2 for orders

```php
function createCustomField(CreateCustomFieldRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateCustomFieldRequest`](../../doc/models/create-custom-field-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreateCustomField`](../../doc/models/create-custom-field.md).

## Example Usage

```php
$body = CreateCustomFieldRequestBuilder::init(
    'Favorite Color',
    5,
    13,
    1,
    [
        'Blue',
        'Green',
        'Red'
    ],
    'my_custom_token_key'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->createCustomField(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreateCustomField:';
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
    "name": "Favorite Color",
    "field_type_id": 5,
    "is_multi": 1,
    "token_key": "my_custom_token_key",
    "id": 350,
    "options": [
      {
        "id": 244,
        "value": "Blue"
      },
      {
        "id": 245,
        "value": "Green"
      },
      {
        "id": 246,
        "value": "Red"
      }
    ],
    "type_id": 3
  }
}
```


# Get Types

Fetch a list of all custom field's types

**Response Data**\
Response parameters expected in custom field's type object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The custom field's type ID.
| name | String | The custom field's name.

```php
function getTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetTypesGetTypes`](../../doc/models/get-types-get-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->getTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetTypesGetTypes:';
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
      "id": 2,
      "name": "Order"
    },
    {
      "id": 3,
      "name": "Product"
    },
    {
      "id": 4,
      "name": "Customer"
    },
    {
      "id": 5,
      "name": "Prospect"
    }
  ]
}
```


# Get Field Types

Fetch a list of all custom field's field types

**Response Data**\
Response parameters expected in custom field's field type object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The custom field's field type ID.
| name | String | The custom field's field name.

```php
function getFieldTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetFieldTypes`](../../doc/models/get-field-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->getFieldTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetFieldTypes:';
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
      "id": 1,
      "name": "Text"
    },
    {
      "id": 2,
      "name": "Numeric"
    },
    {
      "id": 3,
      "name": "Date"
    },
    {
      "id": 4,
      "name": "Boolean"
    },
    {
      "id": 5,
      "name": "Enumeration"
    }
  ]
}
```


# Get Options for Custom Field

Fetch a list of all options attached to requested custom field ID

**Response Data**\
Response parameters expected in custom field's field type object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The option ID.
| name | String | The option name.

```php
function getOptionsForCustomField(string $domain, string $v2Ext, string $customFieldId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customFieldId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetOptionsForCustomField`](../../doc/models/get-options-for-custom-field.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customFieldId = 'custom_field_id2';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->getOptionsForCustomField(
    $domain,
    $v2Ext,
    $customFieldId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetOptionsForCustomField:';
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
      "id": 1,
      "value": "Blue"
    },
    {
      "id": 2,
      "value": "Green"
    },
    {
      "id": 3,
      "value": "Red"
    }
  ]
}
```


# Add Option to Custom Field

Add an option to an existing custom field's option list.

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| value | Required | - | String | The option name.

```php
function addOptionToCustomField(
    AddOptionToCustomFieldRequest $body,
    string $domain,
    string $v2Ext,
    string $customFieldId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddOptionToCustomFieldRequest`](../../doc/models/add-option-to-custom-field-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customFieldId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddOptionToField`](../../doc/models/add-option-to-field.md).

## Example Usage

```php
$body = AddOptionToCustomFieldRequestBuilder::init(
    'Black'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customFieldId = 'custom_field_id2';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->addOptionToCustomField(
    $body,
    $domain,
    $v2Ext,
    $customFieldId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AddOptionToField:';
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
      "id": 1,
      "value": "Blue"
    },
    {
      "id": 2,
      "value": "Green"
    },
    {
      "id": 3,
      "value": "Red"
    },
    {
      "id": 4,
      "value": "Yellow"
    },
    {
      "id": 5,
      "value": "Black"
    }
  ]
}
```


# Delete Custom Field

Delete an existing custom field

```php
function deleteCustomField(string $domain, string $v2Ext, string $customFieldId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customFieldId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customFieldId = 'custom_field_id2';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->deleteCustomField(
    $domain,
    $v2Ext,
    $customFieldId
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


# Delete Option from Custom Field

Delete an existing option from custom field's option list

```php
function deleteOptionFromCustomField(
    string $domain,
    string $v2Ext,
    string $customFieldId,
    string $optionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `customFieldId` | `string` | Template, Required | - |
| `optionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$customFieldId = 'custom_field_id2';

$optionId = 'option_id6';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->deleteOptionFromCustomField(
    $domain,
    $v2Ext,
    $customFieldId,
    $optionId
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


# Add Custom Field Values

Attach an existing orders' custom fields and assign values for them to the order.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| custom_fields | Required | \- | Array | Array of custom fields. |
| custom_fields.\*.id | Required | \- | Integer | The custom field ID. |
| custom_fields.\*.value | Required | \- | String/Boolean | The custom field desired value. In Boolean field type the value can be either 1/0 or true/false. |

```php
function addCustomFieldValues(
    AddCustomFieldValuesRequestAddCustomFieldValues $body,
    string $domain,
    string $v2Ext,
    string $orderId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddCustomFieldValuesRequestAddCustomFieldValues`](../../doc/models/add-custom-field-values-request-add-custom-field-values.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `orderId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddCustomFieldValuesMulti`](../../doc/models/add-custom-field-values-multi.md).

## Example Usage

```php
$body = AddCustomFieldValuesRequestAddCustomFieldValuesBuilder::init(
    [
        CustomFieldAddCustomFieldValuesRequest1Builder::init(
            67,
            [
                821,
                820
            ]
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$orderId = 'order_id6';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->addCustomFieldValues(
    $body,
    $domain,
    $v2Ext,
    $orderId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AddCustomFieldValuesMulti:';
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

Update custom fields list that attached to the order.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| custom_fields | Required | \- | Array | Array of custom fields. |
| custom_fields.\*.id | Required | \- | Integer | The custom field ID. |
| custom_fields.\*.value | Required | \- | String/Boolean | The custom field desired value. In Boolean field type the value can be either 1/0 or true/false. |

```php
function updateCustomFieldValues(
    UpdateCustomFieldValuesRequestUpdateCustomFieldValues $body,
    string $domain,
    string $v2Ext,
    string $orderId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateCustomFieldValuesRequestUpdateCustomFieldValues`](../../doc/models/update-custom-field-values-request-update-custom-field-values.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `orderId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateCustomFieldValues`](../../doc/models/update-custom-field-values.md).

## Example Usage

```php
$body = UpdateCustomFieldValuesRequestUpdateCustomFieldValuesBuilder::init(
    [
        CustomFieldUpdateCustomFieldValuesRequest1Builder::init(
            67,
            [
                195,
                163
            ]
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$orderId = 'order_id6';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->updateCustomFieldValues(
    $body,
    $domain,
    $v2Ext,
    $orderId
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

Delete an existing custom field from the list attached to the order

```php
function deleteCustomFieldValues(
    string $domain,
    string $v2Ext,
    string $orderId,
    string $customFieldId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `orderId` | `string` | Template, Required | - |
| `customFieldId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteCustomFieldValues`](../../doc/models/delete-custom-field-values.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$orderId = 'order_id6';

$customFieldId = 'custom_field_id2';

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->deleteCustomFieldValues(
    $domain,
    $v2Ext,
    $orderId,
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


# Get Order Custom Fields

Fetch a list of all custom fields created for orders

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
function getOrderCustomFields(string $domain, string $v2Ext): ApiResponse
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

$customFieldsController = $client->getCustomFieldsController();
$apiResponse = $customFieldsController->getOrderCustomFields(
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

