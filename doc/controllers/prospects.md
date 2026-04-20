# Prospects

```php
$prospectsController = $client->getProspectsController();
```

## Class Name

`ProspectsController`

## Methods

* [Get Prospect Custom Fields](../../doc/controllers/prospects.md#get-prospect-custom-fields)
* [Add Custom Field Values](../../doc/controllers/prospects.md#add-custom-field-values)
* [Update Custom Field Values](../../doc/controllers/prospects.md#update-custom-field-values)
* [Delete Custom Field Values](../../doc/controllers/prospects.md#delete-custom-field-values)
* [Get Prospect Interests](../../doc/controllers/prospects.md#get-prospect-interests)
* [Create Prospect Interest](../../doc/controllers/prospects.md#create-prospect-interest)


# Get Prospect Custom Fields

Fetch a list of all custom fields created for prospects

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
function getProspectCustomFields(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetProspectCustomFields`](../../doc/models/get-prospect-custom-fields.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$prospectsController = $client->getProspectsController();
$apiResponse = $prospectsController->getProspectCustomFields(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetProspectCustomFields:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Add Custom Field Values

Attach an existing prospect's custom fields and assign values for them to the prospects.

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
    string $prospectId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddCustomFieldValuesRequest`](../../doc/models/add-custom-field-values-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `prospectId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddCustomFieldValues`](../../doc/models/add-custom-field-values.md).

## Example Usage

```php
$body = AddCustomFieldValuesRequestBuilder::init(
    [
        CustomFieldAddCustomFieldValuesRequestBuilder::init(
            256,
            'Manchester City'
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$prospectId = 'prospect_id2';

$prospectsController = $client->getProspectsController();
$apiResponse = $prospectsController->addCustomFieldValues(
    $body,
    $domain,
    $v2Ext,
    $prospectId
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

Update custom fields list that attached to the prospect.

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
    string $prospectId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateCustomFieldValuesRequest`](../../doc/models/update-custom-field-values-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `prospectId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateCustomFieldValues`](../../doc/models/update-custom-field-values.md).

## Example Usage

```php
$body = UpdateCustomFieldValuesRequestBuilder::init(
    [
        CustomFieldUpdateCustomFieldValuesRequestBuilder::init(
            256,
            'Manchester City FC'
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$prospectId = 'prospect_id2';

$prospectsController = $client->getProspectsController();
$apiResponse = $prospectsController->updateCustomFieldValues(
    $body,
    $domain,
    $v2Ext,
    $prospectId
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
    string $prospectId,
    string $customFieldId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `prospectId` | `string` | Template, Required | - |
| `customFieldId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteCustomFieldValues`](../../doc/models/delete-custom-field-values.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$prospectId = 'prospect_id2';

$customFieldId = 'custom_field_id2';

$prospectsController = $client->getProspectsController();
$apiResponse = $prospectsController->deleteCustomFieldValues(
    $domain,
    $v2Ext,
    $prospectId,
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


# Get Prospect Interests

Fetch a list of all interests created for prospects

**Response Data**  
Response parameters expected in interest object contained within the `data` field **array**:

| Field | Data Type | Description |
| --- | --- | --- |
| contact_id | Integer | The interest's contact ID. |
| type_id | Integer | The interest's type ID. |
| entity_type_id | Integer | The interest's entity type ID. |
| entity_id | Integer | The interest's entity ID. |

```php
function getProspectInterests(string $domain, string $v2Ext, string $prospectId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `prospectId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetProspectInterests`](../../doc/models/get-prospect-interests.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$prospectId = 'prospect_id2';

$prospectsController = $client->getProspectsController();
$apiResponse = $prospectsController->getProspectInterests(
    $domain,
    $v2Ext,
    $prospectId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetProspectInterests:';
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
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10241,
      "type_id": 1
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10467,
      "type_id": 1
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10470,
      "type_id": 1
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10478,
      "type_id": 1
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10734,
      "type_id": 1
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10760,
      "type_id": 1
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 11084,
      "type_id": 1
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 11152,
      "type_id": 1
    },
    {
      "contact_id": 7,
      "entity_type_id": 5,
      "entity_id": 1,
      "type_id": 1
    }
  ],
  "first_page_url": "http://denys.dev2.sticky.io/dev/api/v2/prospects/1/interests?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://denys.dev2.sticky.io/dev/api/v2/prospects/1/interests?page=1",
  "next_page_url": null,
  "path": "http://denys.dev2.sticky.io/dev/api/v2/prospects/1/interests",
  "per_page": 15,
  "prev_page_url": null,
  "to": 9,
  "total": 9
}
```


# Create Prospect Interest

Create an interest entity for the prospect.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| id | Required | \- | Integer | The interest entity ID. |
| type | Required | \- | String | The interest's entity type. |

```php
function createProspectInterest(
    CreateProspectInterestRequest $body,
    string $domain,
    string $v2Ext,
    string $prospectId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateProspectInterestRequest`](../../doc/models/create-prospect-interest-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `prospectId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreateProspectInterest`](../../doc/models/create-prospect-interest.md).

## Example Usage

```php
$body = CreateProspectInterestRequestBuilder::init(
    'product',
    148
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$prospectId = 'prospect_id2';

$prospectsController = $client->getProspectsController();
$apiResponse = $prospectsController->createProspectInterest(
    $body,
    $domain,
    $v2Ext,
    $prospectId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreateProspectInterest:';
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
    "type_id": 2,
    "contact_id": 7,
    "entity_type_id": 3,
    "entity_id": "4"
  }
}
```

