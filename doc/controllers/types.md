# Types

```php
$typesController = $client->getTypesController();
```

## Class Name

`TypesController`

## Methods

* [GET History Note Types](../../doc/controllers/types.md#get-history-note-types)
* [GET Note Template Types](../../doc/controllers/types.md#get-note-template-types)
* [Get Shipping Types](../../doc/controllers/types.md#get-shipping-types)
* [Get Shipping Type](../../doc/controllers/types.md#get-shipping-type)
* [Get Shipping Price Types](../../doc/controllers/types.md#get-shipping-price-types)
* [Create Shipping Type](../../doc/controllers/types.md#create-shipping-type)
* [Update Shipping Type](../../doc/controllers/types.md#update-shipping-type)
* [Delete Shipping Type](../../doc/controllers/types.md#delete-shipping-type)


# GET History Note Types

A method to GET the different History Note Types.

**Response Data**\
Response parameters expected in each history note type object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| name                             | String       | The history note type name.                          |

```php
function getHistoryNoteTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetHistoryNoteTypes`](../../doc/models/get-history-note-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$typesController = $client->getTypesController();
$apiResponse = $typesController->getHistoryNoteTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetHistoryNoteTypes:';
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
      "name": "Added Chargeback Status"
    },
    {
      "name": "Added Fraud Status"
    },
    {
      "name": "Added Notes"
    },
    {
      "name": "Added recipient email"
    },
    {
      "name": "Added RMA Status"
    },
    {
      "name": "Additional product added for a subscription order"
    },
    {
      "name": "Additional tracking number for an order"
    },
    {
      "name": "Billing Model updated for a subscription order"
    },
    {
      "name": "Blacklisted Customer"
    },
    {
      "name": "Changed Billing Information"
    },
    {
      "name": "Changed Credit Card Information"
    },
    {
      "name": "Changed Customer Name"
    },
    {
      "name": "Changed Email Address"
    },
    {
      "name": "Changed Expiration Date"
    },
    {
      "name": "Changed Phone Number"
    }
  ],
  "first_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/histories/notes/types?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/histories/notes/types?page=1",
  "next_page_url": null,
  "path": "https://dnvbdemo.sticky.io/api/v2/orders/histories/notes/types",
  "per_page": 15,
  "prev_page_url": null,
  "to": 15,
  "total": 1
}
```


# GET Note Template Types

A method to GET the different History Note Template Types.

**Response Data**\
Response parameters expected in each history note template object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                             | Integer       | The history note template ID.                          |
| name                             | String       | The history note template name.                          |
| description                             | String       | The history note template description.                          |

```php
function getNoteTemplateTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetNoteTemplateTypes`](../../doc/models/get-note-template-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$typesController = $client->getTypesController();
$apiResponse = $typesController->getNoteTemplateTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetNoteTemplateTypes:';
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
      "id": 1,
      "name": "default",
      "description": "Default"
    },
    {
      "id": 2,
      "name": "refund",
      "description": "Refund"
    },
    {
      "id": 3,
      "name": "cancellation",
      "description": "Cancellation"
    },
    {
      "id": 4,
      "name": "subscription_credit",
      "description": "Subscription Credit"
    },
    {
      "id": 5,
      "name": "restart_reset_subscription",
      "description": "Restart / Reset Subscription"
    }
  ],
  "first_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/types?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/types?page=1",
  "next_page_url": null,
  "path": "https://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/types",
  "per_page": 15,
  "prev_page_url": null,
  "to": 5,
  "total": 5
}
```


# Get Shipping Types

Fetch a list of shipping type objects.

**Response Data**  
Response parameters expected in each shipping type object contained within the `data` field **array**:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The shipping type ID. |
| name | String | The shipping type name. |
| code | String | The shipping type code. |
| created_at | String | A timestamp that represents when the shipping type was created. |
| updated_at | String | A timestamp that represents when the shipping type was last updated. |

```php
function getShippingTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetShippingTypes`](../../doc/models/get-shipping-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$typesController = $client->getTypesController();
$apiResponse = $typesController->getShippingTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetShippingTypes:';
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
      "id": 1,
      "name": "First Class Mail",
      "code": "FIRST",
      "created_at": {
        "date": "2021-03-07 21:08:28",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "updated_at": null
    },
    {
      "id": 2,
      "name": "Priority Mail",
      "code": "PRIORITY",
      "created_at": {
        "date": "2021-03-07 21:08:28",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "updated_at": null
    },
    {
      "id": 3,
      "name": "Free Shipping",
      "code": "123",
      "created_at": {
        "date": "2021-04-22 10:22:26",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "updated_at": null
    },
    {
      "id": 4,
      "name": "ALPHA",
      "code": "ALPHA",
      "created_at": {
        "date": "2022-01-13 11:18:17",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "updated_at": null
    }
  ],
  "first_page_url": "http://denys.dev2.sticky.io/dev/api/v2/shipping_type?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://denys.dev2.sticky.io/dev/api/v2/shipping_type?page=1",
  "next_page_url": null,
  "path": "http://denys.dev2.sticky.io/dev/api/v2/shipping_type",
  "per_page": 15,
  "prev_page_url": null,
  "to": 4,
  "total": 4
}
```


# Get Shipping Type

Fetch a specific shipping type object by ID.

**Response Data**  
Response parameters expected in the shipping type object contained within the data field **object**:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The shipping type ID. |
| name | String | The shipping type name. |
| code | String | The shipping type code. |
| created_at | String | A timestamp that represents when the shipping type was created. |
| updated_at | String | A timestamp that represents when the shipping type was last updated. |

```php
function getShippingType(string $domain, string $v2Ext, string $shippingId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `shippingId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetShippingType`](../../doc/models/get-shipping-type.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$shippingId = 'shipping_id6';

$typesController = $client->getTypesController();
$apiResponse = $typesController->getShippingType(
    $domain,
    $v2Ext,
    $shippingId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetShippingType:';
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
    "name": "First Class Mail",
    "code": "FIRST",
    "created_at": {
      "date": "2021-03-07 21:08:28",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": null
  }
}
```


# Get Shipping Price Types

Retrieve a list of shipping price types. These types specify how an order will determine its shipping price.

**Type IDs**

| ID  | Name         | Description                                                                           |
| --- | ------------ | ------------------------------------------------------------------------------------  |
| 1   | Default      | System default, use the shipping method profile settings to determine shipping price. |
| 2   | Initial      | Use the initial price specified in the shipping method profile.                       |
| 3   | Subscription | Use the subscription price specified in the shipping method profile.                  |
| 4   | Custom       | Use a custom price consumed from an external source or related module.                |

**Response Data**

Response parameters expected in each shipping price type object contained within the `data` field **array**:

| Field         | Data Type    | Description                            |
| ------------  | ------------ | -------------------------------------- |
| id     | Integer      | The shipping price type ID.            |
| name   | String       | The shipping price type name.          |
| active | Integer Flag | The shipping price type active status. |

```php
function getShippingPriceTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetShippingPriceTypes`](../../doc/models/get-shipping-price-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$typesController = $client->getTypesController();
$apiResponse = $typesController->getShippingPriceTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetShippingPriceTypes:';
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
      "id": 1,
      "name": "Default",
      "active": 1
    },
    {
      "id": 2,
      "name": "Initial",
      "active": 1
    },
    {
      "id": 3,
      "name": "Subscription",
      "active": 1
    },
    {
      "id": 4,
      "name": "Custom",
      "active": 1
    }
  ],
  "first_page_url": "http://denys.dev2.sticky.io/dev/api/v2/shipping-price-types?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://denys.dev2.sticky.io/dev/api/v2/shipping-price-types?page=1",
  "next_page_url": null,
  "path": "http://denys.dev2.sticky.io/dev/api/v2/shipping-price-types",
  "per_page": 15,
  "prev_page_url": null,
  "to": 4,
  "total": 4
}
```


# Create Shipping Type

Create a shipping type.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| name | Required | \- | String | The shipping type name. |
| code | Required | \- | String | The shipping type code. |

```php
function createShippingType(CreateShippingTypeRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateShippingTypeRequest`](../../doc/models/create-shipping-type-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreateShippingType`](../../doc/models/create-shipping-type.md).

## Example Usage

```php
$body = CreateShippingTypeRequestBuilder::init(
    'Shipping Type Test',
    'TEST'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$typesController = $client->getTypesController();
$apiResponse = $typesController->createShippingType(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreateShippingType:';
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
    "name": "Shipping Type Test",
    "code": "TEST",
    "created_at": {
      "date": "2022-03-03 09:42:13",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2022-03-03 09:42:13",
      "timezone_type": 3,
      "timezone": "America/New_York"
    }
  }
}
```


# Update Shipping Type

Update an existing shipping type.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| name | Required | \- | String | The shipping type name. |
| code | Required | \- | String | The shipping type code. |

```php
function updateShippingType(UpdateShippingTypeRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateShippingTypeRequest`](../../doc/models/update-shipping-type-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateShippingType`](../../doc/models/update-shipping-type.md).

## Example Usage

```php
$body = UpdateShippingTypeRequestBuilder::init(
    'USPS First Class Mail',
    'USPS_FC'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$typesController = $client->getTypesController();
$apiResponse = $typesController->updateShippingType(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateShippingType:';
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
    "name": "USPS First Class Mail",
    "code": "USPS_FC",
    "created_at": {
      "date": "2022-03-03 09:42:13",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2022-03-03 09:49:05",
      "timezone_type": 3,
      "timezone": "America/New_York"
    }
  }
}
```


# Delete Shipping Type

Delete an existing shipping type.

```php
function deleteShippingType(string $domain, string $v2Ext, string $shippingId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `shippingId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteShippingType`](../../doc/models/delete-shipping-type.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$shippingId = 'shipping_id6';

$typesController = $client->getTypesController();
$apiResponse = $typesController->deleteShippingType(
    $domain,
    $v2Ext,
    $shippingId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteShippingType:';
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

