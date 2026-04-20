# Warehouse

Manage your platform warehouse using the warehouse API.  
Below you will find methods related to warehouse.

```php
$warehouseController = $client->getWarehouseController();
```

## Class Name

`WarehouseController`

## Methods

* [Get All Warehouses](../../doc/controllers/warehouse.md#get-all-warehouses)
* [Get Warehouse](../../doc/controllers/warehouse.md#get-warehouse)
* [Update Warehouse](../../doc/controllers/warehouse.md#update-warehouse)
* [Delete Warehouse](../../doc/controllers/warehouse.md#delete-warehouse)
* [Create Warehouse](../../doc/controllers/warehouse.md#create-warehouse)


# Get All Warehouses

This method is used to get all warehouse.

## Response Parameters

Response parameters contained within the `data` field **object**:

| Parameter | Type | Description |
| --- | --- | --- |
| id | Number | This is the warehouse ID. |
| name | String | This is the warehouse name. |
| description | String | This is the description of warehouse. |
| address_1 | String | This is the first address of warehouse. |
| address_2 | String | This is the second address of warehouse. |
| city | String | This is the city name where warehouse located. |
| state | String | This is the state code where warehouse located. |
| zip | Number | This is the zip code. |
| country_id | Number | This is the country id. |
| active | Boolean Flag | This is the warehouse status. It's return Boolean value 0/1. |
| created_by | Number | This is the id of the user who created this warehouse. |
| updated_by | Number | This is the id of the user who updated this warehouse. |

```php
function getAllWarehouses(string $domain, string $v2Ext): ApiResponse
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

$warehouseController = $client->getWarehouseController();
$apiResponse = $warehouseController->getAllWarehouses(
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


# Get Warehouse

This method is used to get a single warehouse details.

## Response Parameters

Response parameters contained within the `data` field **object**:

| Parameter | Type | Description |
| --- | --- | --- |
| id | Number | This is the warehouse ID. |
| name | String | This is the warehouse name. |
| description | String | This is the description of warehouse. |
| address_1 | String | This is the first address of warehouse. |
| address_2 | String | This is the second address of warehouse. |
| city | String | This is the city name where warehouse located. |
| state | String | This is the state code where warehouse located. |
| zip | Number | This is the zip code. |
| country_id | Number | This is the country id. |
| active | Boolean Flag | This is the warehouse status. It's return Boolean value 0/1. |
| created_by | Number | This is the id of the user who created this warehouse. |
| updated_by | Number | This is the id of the user who updated this warehouse. |

```php
function getWarehouse(string $domain, string $v2Ext, string $warehouseId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `warehouseId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$warehouseId = 'warehouse_id8';

$warehouseController = $client->getWarehouseController();
$apiResponse = $warehouseController->getWarehouse(
    $domain,
    $v2Ext,
    $warehouseId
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


# Update Warehouse

This method is used to update a single warehouse details.

## Request Data

Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| name | Optional | \- | String | This is the warehouse name. |
| description | Optional | \- | String | This is the description of warehouse. |
| address_1 | Optional | \- | String | This is the first address of warehouse. |
| address_2 | Optional | \- | String | This is the second address of warehouse. |
| city | Optional | \- | String | This is the city name where warehouse located. |
| state | Optional | \- | String | This is the state code. |
| zip | Optional | \- | Numeric | This is the zip code. |
| country_id | Optional | \- | Numeric | This is the country id. |
| active | Optional | \- | Boolean | This is the warehouse status. There value should be 0 or 1. |

## Response Parameters

Response parameters contained within the `data` field **object**:

| Parameter | Type | Description |
| --- | --- | --- |
| id | Number | This is the warehouse ID. |
| name | String | This is the warehouse name. |
| description | String | This is the description of warehouse. |
| address_1 | String | This is the first address of warehouse. |
| address_2 | String | This is the second address of warehouse. |
| city | String | This is the city name where warehouse located. |
| state | String | This is the state code where warehouse located. |
| zip | Number | This is the zip code. |
| country_id | Number | This is the country id. |
| active | Boolean Flag | This is the warehouse status. It's return Boolean value 0/1. |
| created_by | Number | This is the id of the user who created this warehouse. |
| updated_by | Number | This is the id of the user who updated this warehouse. |

```php
function updateWarehouse(
    UpdateWarehouseRequest $body,
    string $domain,
    string $v2Ext,
    string $warehouseId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateWarehouseRequest`](../../doc/models/update-warehouse-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `warehouseId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateWarehouseRequestBuilder::init(
    'Test Warehouse Name-New',
    'testdescriptionNew',
    '1234 main new str',
    'new suite3',
    'NOrlando',
    'FLU',
    '32821',
    223,
    0
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$warehouseId = 'warehouse_id8';

$warehouseController = $client->getWarehouseController();
$apiResponse = $warehouseController->updateWarehouse(
    $body,
    $domain,
    $v2Ext,
    $warehouseId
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


# Delete Warehouse

Delete an existing warehouse.

```php
function deleteWarehouse(string $domain, string $v2Ext, string $warehouseId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `warehouseId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$warehouseId = 'warehouse_id8';

$warehouseController = $client->getWarehouseController();
$apiResponse = $warehouseController->deleteWarehouse(
    $domain,
    $v2Ext,
    $warehouseId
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


# Create Warehouse

This method is used to update a single warehouse details.

## Request Data

Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| country_id | Required | \- | Integer | This is the country id. |
| name | Required | \- | String(255) | This is the warehouse name. |
| description | Optional | \- | String(255) | This is the description of warehouse. |
| address_1 | Optional | \- | String(255) | This is the first address of warehouse. |
| address_2 | Optional | \- | String(255) | This is the second address of warehouse. |
| city | Optional | \- | String(255) | This is the city name where warehouse located. |
| state | Optional | \- | String(8) | This is the state code. |
| zip | Optional | \- | String(11) | This is the zip code. |
| active | Optional | \- | Boolean | This is the warehouse status. There value should be 0 or 1. |

## Response Parameters

Response parameters contained within the `data` field **object**:

| Parameter | Type | Description |
| --- | --- | --- |
| id | Number | This is the warehouse ID. |
| name | String | This is the warehouse name. |
| description | String | This is the description of warehouse. |
| address_1 | String | This is the first address of warehouse. |
| address_2 | String | This is the second address of warehouse. |
| city | String | This is the city name where warehouse located. |
| state | String | This is the state code where warehouse located. |
| zip | String | This is the zip code. |
| country_id | Integer | This is the country id. |
| active | Boolean Flag | This is the warehouse status. It's return Boolean value 0/1. |
| created_by | Integer | This is the id of the user who created this warehouse. |
| updated_by | Integer | This is the id of the user who updated this warehouse. |

```php
function createWarehouse(
    string $name,
    string $description,
    string $address1,
    string $address2,
    string $city,
    string $state,
    int $zip,
    int $countryId,
    int $active,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Form, Required | The warehouse name. |
| `description` | `string` | Form, Required | The warehouse description. |
| `address1` | `string` | Form, Required | The warehouse address 1. |
| `address2` | `string` | Form, Required | The warehouse address 2. |
| `city` | `string` | Form, Required | The warehouse city. |
| `state` | `string` | Form, Required | The warehouse located state code. |
| `zip` | `int` | Form, Required | The warehouse zip code. |
| `countryId` | `int` | Form, Required | The warehouse country id. |
| `active` | `int` | Form, Required | The warehouse status. It should be Boolean value 0 or 1. |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$name = 'Test Warehouse Name-New';

$description = 'Test description new';

$address1 = '1234 main new str';

$address2 = 'new suite3';

$city = 'NOrlando';

$state = 'FLU';

$zip = 32821;

$countryId = 223;

$active = 1;

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$warehouseController = $client->getWarehouseController();
$apiResponse = $warehouseController->createWarehouse(
    $name,
    $description,
    $address1,
    $address2,
    $city,
    $state,
    $zip,
    $countryId,
    $active,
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

