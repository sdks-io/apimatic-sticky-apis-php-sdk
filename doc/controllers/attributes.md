# Attributes

Below you will find methods related to Product Attributes which is to be used in tandem with Product Variants

```php
$attributesController = $client->getAttributesController();
```

## Class Name

`AttributesController`

## Methods

* [Get Product Attributes](../../doc/controllers/attributes.md#get-product-attributes)
* [Add Product Attributes](../../doc/controllers/attributes.md#add-product-attributes)
* [Delete Product Attributes](../../doc/controllers/attributes.md#delete-product-attributes)


# Get Product Attributes

Fetch a list of variant attributes from a product.

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field           | Data Type | Description                                   |
| --------------- | --------- | --------------------------------------------- |
| id              | Integer   | The created attribute ID.                     |
| name            | String    | The variant attribute name.                   |
| options         | Array     | An array of product attribute option objects. |
| options.\*.id   | Integer   | The option ID.                                |
| options.\*.name | String    | The option name.                              |

```php
function getProductAttributes(string $domain, string $v2Ext, string $productId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetProductAttributes`](../../doc/models/get-product-attributes.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$attributesController = $client->getAttributesController();
$apiResponse = $attributesController->getProductAttributes(
    $domain,
    $v2Ext,
    $productId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetProductAttributes:';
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
      "id": 20,
      "name": "Color",
      "options": [
        {
          "id": 21,
          "name": "Black"
        },
        {
          "id": 22,
          "name": "White"
        },
        {
          "id": 23,
          "name": "Red"
        },
        {
          "id": 24,
          "name": "Green"
        }
      ]
    }
  ]
}
```


# Add Product Attributes

Add one or more variant attributes to a product.

**NOTE**: This method will update the attributes of the product to the set passed in the request. If you would like to keep your existent configuration of attributtes, these should be passed along in the request.

**Request Data**\
Request parameters expected during this API call:

| Field                 | Requirement | Default | Data Type    | Description                            |
| --------------------- | ----------- | ------- | ------------ | -------------------------------------- |
| attributes            | Required    | -       | Array        | An array of product attribute objects. |
| attributes.\*.name    | Required    | -       | String       | The attribute name. |
| attributes.\*.options | Required    | -       | Array        | An array of attribute option names. |
| auto_create_variants  | Optional    | -       | Integer Flag | Flag that tells the system to automatically create variants from the list of options. |

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field           | Data Type | Description                                   |
| --------------- | --------- | --------------------------------------------- |
| id              | Integer   | The created attribute ID.                     |
| name            | String    | The variant attribute name.                   |
| options         | Array     | An array of product attribute option objects. |
| options.\*.id   | Integer   | The option ID.                                |
| options.\*.name | String    | The option name.                              |

```php
function addProductAttributes(
    AddProductAttributesRequest $body,
    string $domain,
    string $v2Ext,
    string $productId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddProductAttributesRequest`](../../doc/models/add-product-attributes-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddProductAttributes`](../../doc/models/add-product-attributes.md).

## Example Usage

```php
$body = AddProductAttributesRequestBuilder::init(
    1,
    [
        AttributeBuilder::init(
            'Brand',
            [
                'NIKE',
                'ReeBok',
                'PuMa'
            ]
        )->build(),
        AttributeBuilder::init(
            'Color',
            [
                'ReD',
                'GrEeN',
                'bLuE'
            ]
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$attributesController = $client->getAttributesController();
$apiResponse = $attributesController->addProductAttributes(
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
    echo 'AddProductAttributes:';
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
      "id": 20,
      "name": "Color",
      "options": [
        {
          "id": 21,
          "name": "Black"
        },
        {
          "id": 22,
          "name": "White"
        },
        {
          "id": 23,
          "name": "Red"
        },
        {
          "id": 24,
          "name": "Green"
        }
      ]
    }
  ]
}
```


# Delete Product Attributes

Delete one or more variant attributes from a product.

**NOTE**: If `ALL` is passed as a value all options and the attribute itself are going to get deleted.

**Request Data**\
Request parameters expected during this API call:

| Field                 | Requirement | Default | Data Type | Description                            |
| --------------------- | ----------- | ------- | --------- | -------------------------------------- |
| attributes            | Required    | -       | Array     | An array of product attribute objects. |
| attributes.\*.options | Required    | -       | Array     | An array of attribute option names. Can pass `ALL` as an array value to delete all options under this attribute. |

**Response Data**\
No data is returned. Look for a standard standard `SUCCESS` indicator in the `status` field.

```php
function deleteProductAttributes(string $body, string $domain, string $v2Ext, string $productId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `string` | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteProductAttributes`](../../doc/models/delete-product-attributes.md).

## Example Usage

```php
$body = '{
   "attributes": [
      {
         "id": 1547,
         "options": [
            "ALL"
         ]
      },
      {
         "id": 1550,
         "options": [
            "id": 1552
         ]
      },
      {
         "id": 1553,
         "options": [
            "ALL"
         ]
      },
      {
         "id": 1556,
         "options": [
            "ALL"
         ]
      },
      {
         "id": 1559,
         "options": [
            "ALL"
         ]
      }
   ]
}';

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$attributesController = $client->getAttributesController();
$apiResponse = $attributesController->deleteProductAttributes(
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
    echo 'DeleteProductAttributes:';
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

