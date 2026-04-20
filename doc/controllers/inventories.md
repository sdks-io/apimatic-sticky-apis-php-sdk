# Inventories

Manage your platform inventory of the products using the inventory API.  
Below you will find methods related to inventory.

```php
$inventoriesController = $client->getInventoriesController();
```

## Class Name

`InventoriesController`

## Methods

* [Get All Inventories](../../doc/controllers/inventories.md#get-all-inventories)
* [Get Product Inventories](../../doc/controllers/inventories.md#get-product-inventories)
* [Update Inventory](../../doc/controllers/inventories.md#update-inventory)
* [Update Variant Inventory](../../doc/controllers/inventories.md#update-variant-inventory)
* [Get Variant Inventory](../../doc/controllers/inventories.md#get-variant-inventory)


# Get All Inventories

This method is used to get all Inventories.

## Response Parameters

Response parameters contained within the `data` field **object**:

| Parameter | Type | Description |
| --- | --- | --- |
| id | int | This is the ID for the related inventory. |
| product_id | int | This is the product id of the related inventory. |
| quantity | int | This is the current quantity (initial excludes shipped) |
| allocated_quantity | int | This is the purchased quantity but not shipped yet.  <br>(after shipping item quantity gets decremented) |
| product_name | string | This is the name of the product. |
| sku | string | The product SKU identifier. |
| warehouse_info | json | Warehouse object related to inventory.  <br>(Warehouse **id** and **name** will be inside of this object) |
| variant_info | json | This is the variant info object of the product. This will show only if product has variants. |

```php
function getAllInventories(string $domain, string $v2Ext): ApiResponse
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

$inventoriesController = $client->getInventoriesController();
$apiResponse = $inventoriesController->getAllInventories(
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


# Get Product Inventories

Get all inventories for a single product by passing product id in URL.

## Response Parameters

Response parameters contained within the `data` field **object**:

| Parameter | Type | Description |
| --- | --- | --- |
| id | int | This is the ID for the related inventory. |
| product_id | int | This is the product id of the related inventory. |
| quantity | int | This is the current quantity (initial excludes shipped) |
| allocated_quantity | int | This is the purchased quantity but not shipped yet. (after shipping item quantity gets decremented) |
| product_name | string | This is the name of the product. |
| sku | string | The product SKU identifier. |
| warehouse_info | json | Warehouse object related to inventory. (Warehouse **id** and **name** will be inside of this object) |

```php
function getProductInventories(string $domain, string $v2Ext, string $productId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$inventoriesController = $client->getInventoriesController();
$apiResponse = $inventoriesController->getProductInventories(
    $domain,
    $v2Ext,
    $productId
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


# Update Inventory

Update an existing product inventory.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| warehouse_id | Required | \- | Numeric | The warehouse id for product. |
| quantity | Required |  | Numeric | This is the current quantity (initial excludes shipped) |
| name | Optional | \- | String | This is the name of the product. It should be max 255 character. |
| description | Optional | \- | String | This is the description of the product. It should be max 1000 character. |
| initial_quantity | Optional | \- | Numeric | This is the initially entered quantity for product inventory. |
| inventory_threshold | Optional | \- | Numeric | Quantity in which we should initiate events (reorder etc…) |
| reorder_amount | Optional | \- | Numeric | Reorder amount is the amount we need to request to reorder. |

**Response Data**

Response parameters contained within the `data` field **object**:

| Parameter | Type | Description |
| --- | --- | --- |
| id | int | This is the ID for the related inventory. |
| product_id | int | This is the product id of the related inventory. |
| quantity | int | This is the current quantity (initial excludes shipped) |
| allocated_quantity | int | This is the purchased quantity but not shipped yet. (after shipping item quantity gets decremented) |
| product_name | string | This is the name of the product. |
| sku | string | The product SKU identifier. |
| warehouse_info | json | Warehouse object related to inventory. (Warehouse **id** and **name** will be inside of this object) |

```php
function updateInventory(
    UpdateInventoryRequest $body,
    string $domain,
    string $v2Ext,
    string $productId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateInventoryRequest`](../../doc/models/update-inventory-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateInventoryRequestBuilder::init(
    'Empty Wash JUG',
    'Empty Wash JUG',
    100,
    105,
    5,
    99,
    1
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$inventoriesController = $client->getInventoriesController();
$apiResponse = $inventoriesController->updateInventory(
    $body,
    $domain,
    $v2Ext,
    $productId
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


# Update Variant Inventory

Update an existing product inventory.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| warehouse_id | Required | \- | Numeric | The warehouse id for product. |
| quantity | Required | \- | Numeric | This is the current quantity (initial excludes shipped) |
| name | Optional | \- | String | The name of product. |
| description | Optional | \- | String | The description of product. |
| initial_quantity | Optional | \- | Numeric | The initially entered quantity. |
| inventory_threshold | Optional | \- | Numeric | Quantity in which we should initiate events (reorder etc…) |
| reorder_amount | Optional | \- | Numeric | Reorder amount is the amount we need to request to reorder. |

**Response Data**

Response parameters contained within the `data` field **object**:

| Parameter | Type | Description |
| --- | --- | --- |
| id | int | This is the ID for the related inventory. |
| product_id | int | This is the product_id of the related inventory. |
| quantity | int | This is the current quantity (initial excludes shipped) |
| allocated_quantity | int | This is the purchased quantity but not shipped yet. (after shipping item quantity gets decremented) |
| product_name | string | This is the name of the product. |
| sku | string | The product SKU identifier. |
| warehouse_info | json | Warehouse object related to inventory. (Warehouse id and name will be inside of this object) |

```php
function updateVariantInventory(
    UpdateVariantInventoryRequest $body,
    string $domain,
    string $v2Ext,
    string $productId,
    string $variantId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateVariantInventoryRequest`](../../doc/models/update-variant-inventory-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `variantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateVariantInventoryRequestBuilder::init(
    'Empty Wash JUG',
    'Empty Wash JUG',
    100,
    105,
    5,
    99,
    1
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantId = 'variant_id4';

$inventoriesController = $client->getInventoriesController();
$apiResponse = $inventoriesController->updateVariantInventory(
    $body,
    $domain,
    $v2Ext,
    $productId,
    $variantId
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


# Get Variant Inventory

## Response Parameters

Response parameters contained within the `data` field **object**:

| Parameter | Type | Description |
| --- | --- | --- |
| id | int | This is the ID for the related inventory. |
| product_id | int | This is the product id of the related inventory. |
| quantity | int | This is the current quantity (initial excludes shipped) |
| allocated_quantity | int | This is the purchased quantity but not shipped yet. (after shipping item quantity gets decremented) |
| product_name | string | This is the name of the product. |
| sku | string | The product SKU identifier. |
| warehouse_info | json | Warehouse object related to inventory. (Warehouse **id** and **name** will be inside of this object) |
| variant_info | json | This is the variant info object of the product. |

```php
function getVariantInventory(string $domain, string $v2Ext, string $productId, string $variantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `variantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantId = 'variant_id4';

$inventoriesController = $client->getInventoriesController();
$apiResponse = $inventoriesController->getVariantInventory(
    $domain,
    $v2Ext,
    $productId,
    $variantId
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

