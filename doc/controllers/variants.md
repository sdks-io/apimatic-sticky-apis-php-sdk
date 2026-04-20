# Variants

Below you will find methods related to Product Variants which is to be used in tandem with Product Attributes

```php
$variantsController = $client->getVariantsController();
```

## Class Name

`VariantsController`

## Methods

* [Get Product Variants](../../doc/controllers/variants.md#get-product-variants)
* [Update Product Variant](../../doc/controllers/variants.md#update-product-variant)
* [Add Product Variant](../../doc/controllers/variants.md#add-product-variant)
* [Delete Product Variant](../../doc/controllers/variants.md#delete-product-variant)


# Get Product Variants

Fetch a list of product variants associated with a single product.

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field                               | Data Type | Description                                                  |
| ----------------------------------- | --------- | ------------------------------------------------------------ |
| id                                  | Integer   | The variant ID.                                              |
| price                               | Numeric   | The variant price.  Will be `null` if it inherits the product price. |
| quantity                            | Integer   | The max quantity of the product variant. Will be `null` if it inherits the product max quantity. |
| weight                              | Numeric   | The weight of the product variant. |
| sku_num                             | String    | The variant SKU identifier. |
| attributes                          | Array     | An array of product variant attribute objects. |
| attributes.\*.id                    | Integer   | The attribute ID. |
| attributes.\*.attribute             | Object    | The product variant attribute object. |
| attributes.\*.attribute.id          | Integer   | The attribute-option ID. |
| attributes.\*.attribute.name        | String    | The attribute name. |
| attributes.\*.attribute.option      | Object    | The attribute option object. |
| attributes.\*.attribute.option.id   | Integer   | The attribute option ID. |
| attributes.\*.attribute.option.name | String    | The attribute option name. |

```php
function getProductVariants(string $domain, string $v2Ext, string $productId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetProductVariants`](../../doc/models/get-product-variants.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantsController = $client->getVariantsController();
$apiResponse = $variantsController->getProductVariants(
    $domain,
    $v2Ext,
    $productId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetProductVariants:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Update Product Variant

Update an existing product variant.

**Request Data**\
Request parameters expected during this API call:

| Field    | Requirement | Default | Data Type | Description                           |
| -------- | ----------- | ------- | --------- | ------------------------------------- |
| price    | Optional    | -       | Numeric   | The new variant price. |
| quantity | Optional    | -       | Integer   | The new variant max quantity. |
| weight   | Optional    | -       | Numeric   | The new variant weight. |
| sku_num  | Required    | -       | String    | The updated product variant sku. |

**Response Data**\
Response parameters contained within the `data` field **object**:

| Field                               | Data Type | Description                                                  |
| ----------------------------------- | --------- | ------------------------------------------------------------ |
| id                                  | Integer   | The variant ID.                                              |
| price                               | Numeric   | The variant price.  Will be `null` if it inherits the product price. |
| quantity                            | Integer   | The max quantity of the product variant. Will be `null` if it inherits the product max quantity. |
| weight                              | Numeric   | The weight of the product variant. |
| sku_num                             | String    | The variant SKU identifier. |
| attributes                          | Array     | An array of product variant attribute objects. |
| attributes.\*.id                    | Integer   | The attribute ID. |
| attributes.\*.attribute             | Object    | The product variant attribute object. |
| attributes.\*.attribute.id          | Integer   | The attribute-option ID. |
| attributes.\*.attribute.name        | String    | The attribute name. |
| attributes.\*.attribute.option      | Object    | The attribute option object. |
| attributes.\*.attribute.option.id   | Integer   | The attribute option ID. |
| attributes.\*.attribute.option.name | String    | The attribute option name. |

```php
function updateProductVariant(
    UpdateProductVariantRequest $body,
    string $domain,
    string $v2Ext,
    string $productId,
    string $variantId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateProductVariantRequest`](../../doc/models/update-product-variant-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `variantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateProductVariant`](../../doc/models/update-product-variant.md).

## Example Usage

```php
$body = UpdateProductVariantRequestBuilder::init(
    5,
    20,
    10.25,
    'newskunumber'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantId = 'variant_id4';

$variantsController = $client->getVariantsController();
$apiResponse = $variantsController->updateProductVariant(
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
    echo 'UpdateProductVariant:';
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
    "id": 18,
    "price": "15",
    "quantity": "1300",
    "weight": "10.25",
    "sku_num": "SHIRT-SKU-1233",
    "attributes": [
      {
        "id": 55,
        "attribute": {
          "id": 25,
          "name": "Size",
          "option": {
            "id": 26,
            "name": "Small"
          }
        }
      }
    ]
  }
}
```


# Add Product Variant

Add a new product variant.

**Request Data**\
Request parameters expected during this API call:

| Field                                | Requirement | Default | Data Type | Description                           |
| ------------------------------------ | ----------- | ------- | --------- | ------------------------------------- |
| variants                             | Required    | -       | Array     | An array of variant objects. |
| variants.\*.price                    | Optional    | -       | Numeric   | The new variant price. |
| variants.\*.quantity                 | Optional    | -       | Integer   | The new variant max quantity. |
| variants.\*.weight                   | Optional    | -       | Numeric   | The new variant weight. |
| variants.\*.sku_num                  | Required    | -       | String    | The updated product variant sku. |
| variants.\*.attributes               | Required    | -       | Array     | An array of attribute objects. |
| variants.\*.attributes               | Required    | -       | Array     | An array of product attribute objects. |
| variants.\*.attributes.\*.id         | Required    | -       | Integer   | The attribute ID. |
| variants.\*.attributes.\*.options    | Required    | -       | Object    | An option object. |
| variants.\*.attributes.\*.options.id | Required    | -       | Integer   | The option ID. |

**Response Data**\
Response parameters contained within the `data` field **object**:

| Field                               | Data Type | Description                                                  |
| ----------------------------------- | --------- | ------------------------------------------------------------ |
| id                                  | Integer   | The variant ID.                                              |
| price                               | Numeric   | The variant price.  Will be `null` if it inherits the product price. |
| quantity                            | Integer   | The max quantity of the product variant. Will be `null` if it inherits the product max quantity. |
| weight                              | Numeric   | The weight of the product variant. |
| sku_num                             | String    | The variant SKU identifier. |
| attributes                          | Array     | An array of product variant attribute objects. |
| attributes.\*.id                    | Integer   | The attribute ID. |
| attributes.\*.attribute             | Object    | The product variant attribute object. |
| attributes.\*.attribute.id          | Integer   | The attribute-option ID. |
| attributes.\*.attribute.name        | String    | The attribute name. |
| attributes.\*.attribute.option      | Object    | The attribute option object. |
| attributes.\*.attribute.option.id   | Integer   | The attribute option ID. |
| attributes.\*.attribute.option.name | String    | The attribute option name. |

```php
function addProductVariant(
    AddProductVariantRequest $body,
    string $domain,
    string $v2Ext,
    string $productId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddProductVariantRequest`](../../doc/models/add-product-variant-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddProductVariant`](../../doc/models/add-product-variant.md).

## Example Usage

```php
$body = AddProductVariantRequestBuilder::init(
    [
        VariantBuilder::init(
            15,
            5,
            15.25,
            'testSKU',
            [
                AttributeVariantBuilder::init(
                    AttributeAttribute1Builder::init(
                        731,
                        OptionAttribute1Builder::init(
                            732
                        )->build()
                    )->build()
                )->build(),
                AttributeVariantBuilder::init(
                    AttributeAttribute1Builder::init(
                        735,
                        OptionAttribute1Builder::init(
                            736
                        )->build()
                    )->build()
                )->build()
            ]
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantsController = $client->getVariantsController();
$apiResponse = $variantsController->addProductVariant(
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
    echo 'AddProductVariant:';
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
    "id": 24,
    "price": "15",
    "quantity": "5",
    "weight": "15.25",
    "sku_num": "testSKU",
    "attributes": [
      {
        "attribute": {
          "id": 731,
          "option": {
            "id": 732
          }
        }
      }
    ]
  }
}
```


# Delete Product Variant

Delete a product variant.

**Response Data**\
Response parameters contained within the `data` field **object**:

| Field                               | Data Type | Description                                                  |
| ----------------------------------- | --------- | ------------------------------------------------------------ |
| id                                  | Integer   | The variant ID.                                              |
| price                               | Numeric   | The variant price.  Will be `null` if it inherits the product price. |
| quantity                            | Integer   | The max quantity of the product variant. Will be `null` if it inherits the product max quantity. |
| weight                              | Numeric   | The weight of the product variant. |
| sku_num                             | String    | The variant SKU identifier. |
| attributes                          | Array     | An array of product variant attribute objects. |
| attributes.\*.id                    | Integer   | The attribute ID. |
| attributes.\*.attribute             | Object    | The product variant attribute object. |
| attributes.\*.attribute.id          | Integer   | The attribute-option ID. |
| attributes.\*.attribute.name        | String    | The attribute name. |
| attributes.\*.attribute.option      | Object    | The attribute option object. |
| attributes.\*.attribute.option.id   | Integer   | The attribute option ID. |
| attributes.\*.attribute.option.name | String    | The attribute option name. |

```php
function deleteProductVariant(string $domain, string $v2Ext, string $productId, string $variantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `variantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteProductVariant`](../../doc/models/delete-product-variant.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantId = 'variant_id4';

$variantsController = $client->getVariantsController();
$apiResponse = $variantsController->deleteProductVariant(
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
    echo 'DeleteProductVariant:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

