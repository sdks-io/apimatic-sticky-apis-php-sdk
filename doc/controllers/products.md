# Products

```php
$productsController = $client->getProductsController();
```

## Class Name

`ProductsController`

## Methods

* [Change Recurring Product](../../doc/controllers/products.md#change-recurring-product)
* [Get Available Products](../../doc/controllers/products.md#get-available-products)
* [Add Product](../../doc/controllers/products.md#add-product)
* [Get Products](../../doc/controllers/products.md#get-products)
* [Get Product](../../doc/controllers/products.md#get-product)
* [Update Product](../../doc/controllers/products.md#update-product)
* [Delete Product](../../doc/controllers/products.md#delete-product)
* [Get Product Custom Fields](../../doc/controllers/products.md#get-product-custom-fields)
* [Add Custom Field Values](../../doc/controllers/products.md#add-custom-field-values)
* [Update Custom Field Values](../../doc/controllers/products.md#update-custom-field-values)
* [Delete Custom Field Values](../../doc/controllers/products.md#delete-custom-field-values)
* [Get Assigned Product License Keys](../../doc/controllers/products.md#get-assigned-product-license-keys)
* [Get Unassigned Product License Keys](../../doc/controllers/products.md#get-unassigned-product-license-keys)


# Change Recurring Product

Changes the recurring parameters for a recurring product.

**Request Data**\
Request parameters expected during this API call:

| Field                             | Requirement | Default | Data Type    | Description                            |
| --------------------------------- | -------- | --- | ------------ | -------------------------------------- |
| product_id                              | Required | - | Integer       | The Recurring Product ID.                     |
| variant_id                              | Optional | - | Integer       | The Recurring Product variant ID.                     |
| allow_product_swap                              | Optional | - | Boolean       | Determines if the Recurring Product can be swapped with variants.                     |
| children                              | Optional | - | Array       | List of children products for the Recurring Product.                     |
| children.product_id                              | Optional | - | Integer       | The children product ID.                     |
| children.quantity                              | Optional | - | Integer       | The children product quantity.                     |

```php
function changeRecurringProduct(
    ChangeRecurringProductRequest $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ChangeRecurringProductRequest`](../../doc/models/change-recurring-product-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ChangeRecurringProductWithChildren`](../../doc/models/change-recurring-product-with-children.md).

## Example Usage

```php
$body = ChangeRecurringProductRequestBuilder::init(
    9,
    [
        ChildBuilder::init(
            12,
            1
        )->build(),
        ChildBuilder::init(
            13,
            2
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$productsController = $client->getProductsController();
$apiResponse = $productsController->changeRecurringProduct(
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
    echo 'ChangeRecurringProductWithChildren:';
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
| 404 | Not Found | [`ChangeRecurringProductInvalidIdException`](../../doc/models/change-recurring-product-invalid-id-exception.md) |
| 422 | Unprocessable Entity | [`ChangeRecurringProductProductNotAvailableOfferException`](../../doc/models/change-recurring-product-product-not-available-offer-exception.md) |


# Get Available Products

Get options for next recurring product.

**Response Data**\
Response parameters expected in each trial workflow object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                               | Integer      | The product ID.                       |
| name                               | String      | The product name.                       |
| is_bundle                               | Boolean      | True if the product is in bundle.                       |
| is_custom_bundle                               | Boolean      | True if the product is in a custom bundle.                       |
| children                               | Array      | List of children products for the Recurring Product.                       |
| children.product_id                               | Integer      | The children product ID.                       |
| children.quantity                               | Integer      | The children product quantity.                       |

```php
function getAvailableProducts(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetAvailableProductsWithBundles`](../../doc/models/get-available-products-with-bundles.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$productsController = $client->getProductsController();
$apiResponse = $productsController->getAvailableProducts(
    $domain,
    $v2Ext,
    $subscriptionId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetAvailableProductsWithBundles:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Add Product

Create a new standard, bundle, or variant product.

**Request Data**\
Request parameters expected during this API call:

| Field                               | Requirement | Default | Data Type    | Description                            |
| ----------------------------------- | ----------- | ------- | ------------ | -------------------------------------- |
| name                                | Required    | -       | String       | The product name. |
| sku                                 | Required    | -       | String       | The product SKU identifier |
| category_id                         | Required    | -       | Integer      | The product category ID. |
| price                               | Required    | -       | Numeric      | The product price. |
| cost_of_goods                       | Required    | -       | Numeric      | The cost of goods sold. |
| restocking_fee                      | Required    | -       | Numeric      | The restocking fee. |
| max_quantity                        | Required    | -       | Integer      | The maximum quantity allowed per order for the product. |
| description                         | Optional    | -       | String       | the product description. |
| tax_code                            | Optional    | -       | String       | User-defined product tax code. |
| is_taxable                          | Optional    | -       | Integer Flag | A flag that determines whether or not the product is taxable. |
| is_delivery_confirm                 | Optional    | -       | Integer Flag | A flag that determines whether or not delivery confirmation is required. |
| is_signature_confirm                | Optional    | -       | Integer Flag | A flag that determines whether or not signature confirmation is required. |
| is_qty_preserved                    | Optional    | -       | Integer Flag | A flag that determines whether or not quantity is preserved upon rebill. |
| is_collections_enabled              | Optional    | -       | Integer Flag | A flag that determines whether or not this product is eligible for collections. |
| weight                              | Optional    | -       | Numeric      | The product weight. |
| weight_unit_id                      | Optional    | -       | Integer      | The product weight unit ID. |
| bundle                              | Optional    | -       | Object       | (Bundle products only) A product bundle configuration object. |
| bundle.type_id                      | Conditional | -       | Integer      | The product bundle type ID. |
| bundle.price_type_id                | Conditional | -       | Integer      | The product bundle price type ID. |
| bundle.max_items                    | Conditional | -       | Integer      | The maximum items allowed in a bundle. |
| bundle.children                     | Optional    | -       | Array        | An array of product bundle children objects (pre-built bundles). |
| bundle.children.\*.product_id       | Conditional | -       | Integer      | The child product ID. |
| bundle.children.\*.quantity         | Conditional | -       | Integer      | The child product quantity. |
| shipping_restrictions               | Optional    | -       | Array        | An array of shipping restriction objects. |
| shipping_restrictions.\*.country_id | Conditional | -       | Integer      | The shipping restriction country ID. |
| shipping_restrictions.\*.values     | Conditional | -       | Array        | An array of shipping restriction values. |
| shipping_restrictions.\*.values.\*  | Conditional | -       | String       | Shipping restriction value. |
| auto_create_variants                | Optional    | -       | Integer Flag | A flag that determines whether or not to create variants based on the provided attributes. |
| attributes                          | Optional    | -       | Array        | An array of product variant attributes. |
| attributes.\*.name                  | Conditional | -       | String       | Variant attribute name. |
| attributes.\*.options               | Conditional | -       | Array        | An array of variant attribute options. |
| attributes.\*.options.\*            | Conditional | -       | String       | Variant attribute option name. |
| paired_product_ids                  | Optional    | -       | Array        | An array of paired product IDs. |
| paired_product_ids.\*               | Conditional | -       | Integer      | Paired product ID. |

**Response Data**\
Response parameters contained within the `data` field **object**:

| Field                         | Data Type    | Description                                                  |
| ----------------------------- | ------------ | ------------------------------------------------------------ |
| id                            | Integer      | The product ID. |
| is_trial_product              | Integer Flag | A flag that determines whether or not the product is a trial product. |
| is_shippable                  | Integer Flag | A flag that determines whether or not the product is shippable. |
| tax_code                      | String       | User-defined tax-code. |
| is_licensed                   | Integer Flag | A flag that determines whether or not the product is a license product. |
| name                          | String       | The product name. |
| description                   | String       | The product description. |
| sku                           | String       | The product SKU identifier. |
| price                         | Numeric      | The product base price. |
| weight                        | Numeric      | The product weight. |
| declared_value                | Numeric      | The product declared value. |
| restocking_fee                | Numeric      | The product restocking fee. |
| cost_of_goods                 | Numeric      | The cost of goods sold. |
| max_quantity                  | Integer      | The maximum quantity allowed for purchase per order. |
| created_at                    | Object       | Nullable creation timestamp object. |
| created_at.date               | String       | The creation timestamp. |
| created_at.timezone_type      | Integer      | The creation timezone type ID. |
| created_at.timezone           | String       | The creation timezone. |
| updated_at                    | Object       | Nullable last updated timestamp object. |
| updated_at.date               | String       | The last updated timestamp. |
| updated_at.timezone_type      | Integer      | The last updated timezone type ID. |
| updated_at.timezone           | String       | The last updated timezone. |
| custom_fields                 | Array        | An array of custom field objects. |
| vertical                      | Object       | The vertical object associated with the product. |
| vertical.id                   | Integer      | The vertical ID. |
| vertical.name                 | String       | The vertical name. |
| category_id                   | Integer      | The category ID. |
| category                      | Object       | The image ID. |
| category.id                   | Integer      | The category object associated with the product. |
| category.name                 | String       | The category name. |
| category.description          | String       | The category description. |
| is_bundle                     | Integer Flag | A flag that determines whether or not the product is a bundle. |
| is_custom_bundle              | Integer Flag | A flag that determines whether or not the product is a custom bundle. |
| shipping_restrictions         | Array        | An array of shipping restriction objects. |
| paired_product_ids            | Array        | An array of paired product IDs. |
| weight_unit                   | Object       | The weight unit type object. |
| weight_unit.id                | Integer      | The weight unit type ID. |
| weight_unit.name              | String       | The weight unit type name. |
| weight_unit.abbreviation      | String       | The weight unit type abbreviation. |
| bundle_type                   | Object       | The bundle type object. |
| bundle_type.id                | Integer      | The bundle type ID. |
| bundle_type.name              | String       | The bundle type name. |
| price_type                    | Object       | The bundle price type object. |
| price_type.id                 | Integer      | The bundle price type ID. |
| price_type.name               | String       | The bundle price type name. |
| bundle_children               | Array        | An array of bundle children objects. |
| bundle_children.\*.quantity   | Integer      | The bundle child quantity. |
| bundle_children.\*.id         | Integer      | The bundle child product ID. |
| bundle_children.\*.product_id | Integer      | The bundle child product ID. |
| bundle_children.\*.name       | String       | The bundle child product name. |
| attributes                    | Array        | An array of product variant attributes. |
| variants                      | Array        | An array of product variant objects. |
| is_variant_enabled            | Integer Flag | A flag that determines whether or not the product has variants. |
| images                        | Array        | An array of image objects. |

```php
function addProduct(AddProductRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddProductRequest`](../../doc/models/add-product-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddProductPrebuiltFixedPriceBundle`](../../doc/models/add-product-prebuilt-fixed-price-bundle.md).

## Example Usage

```php
$body = AddProductRequestBuilder::init(
    'Adding Example Product',
    'ABC1234343433',
    1,
    'Describe me in just a few words please.',
    999.99,
    10,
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

$productsController = $client->getProductsController();
$apiResponse = $productsController->addProduct(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AddProductPrebuiltFixedPriceBundle:';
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
    "is_shippable": 1,
    "tax_code": null,
    "is_licensed": 0,
    "id": 45,
    "name": "Adding Example Product",
    "description": "Describe me in just a few words please.",
    "sku": "ABC1234343433",
    "price": "999.9900",
    "weight": 0,
    "declared_value": "0.00",
    "restocking_fee": "0.00",
    "cost_of_goods": "0.00",
    "max_quantity": 10,
    "created_at": {
      "date": "2020-02-11 09:42:35.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2020-02-11 09:42:37.000000",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "custom_fields": [],
    "vertical": [],
    "category_id": 1,
    "is_bundle": 1,
    "is_custom_bundle": 0,
    "shipping_restrictions": [],
    "weight_unit": {
      "id": 1,
      "name": "ounces",
      "abbreviation": "oz"
    },
    "bundle_type": {
      "id": 1,
      "name": "Pre-built"
    },
    "price_type": {
      "id": 1,
      "name": "Fixed"
    },
    "bundle_children": [
      {
        "quantity": 2,
        "product_id": 1,
        "name": "Movie Ticket"
      },
      {
        "quantity": 3,
        "product_id": 2,
        "name": "Hat"
      }
    ]
  }
}
```


# Get Products

Fetch a list of products.

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field                    | Data Type    | Description                                                  |
| ------------------------ | ------------ | ------------------------------------------------------------ |
| id                       | Integer      | The product ID. |
| is_trial_product         | Integer Flag | A flag that determines whether or not the product is a trial product. |
| is_shippable             | Integer Flag | A flag that determines whether or not the product is shippable. |
| tax_code                 | String       | User-defined tax-code. |
| is_licensed              | Integer Flag | A flag that determines whether or not the product is a license product. |
| name                     | String       | The product name. |
| description              | String       | The product description. |
| sku                      | String       | The product SKU identifier. |
| price                    | Numeric      | The product base price. |
| weight                   | Numeric      | The product weight. |
| declared_value           | Numeric      | The product declared value. |
| restocking_fee           | Numeric      | The product restocking fee. |
| cost_of_goods            | Numeric      | The cost of goods sold. |
| max_quantity             | Integer      | The maximum quantity allowed for purchase per order. |
| created_at               | Object       | Nullable creation timestamp object. |
| created_at.date          | String       | The creation timestamp. |
| created_at.timezone_type | Integer      | The creation timezone type ID. |
| created_at.timezone      | String       | The creation timezone. |
| updated_at               | Object       | Nullable last updated timestamp object. |
| updated_at.date          | String       | The last updated timestamp. |
| updated_at.timezone_type | Integer      | The last updated timezone type ID. |
| updated_at.timezone      | String       | The last updated timezone. |
| custom_fields            | Array        | An array of custom field objects. |
| vertical                 | Object       | The vertical object associated with the product. |
| vertical.id              | Integer      | The vertical ID. |
| vertical.name            | String       | The vertical name. |
| category_id              | Integer      | The category ID. |
| category                 | Object       | The image ID. |
| category.id              | Integer      | The category object associated with the product. |
| category.name            | String       | The category name. |
| category.description     | String       | The category description. |
| is_bundle                | Integer Flag | A flag that determines whether or not the product is a bundle. |
| is_custom_bundle         | Integer Flag | A flag that determines whether or not the product is a custom bundle. |
| is_variant_enabled       | Integer Flag | A flag that determines whether or not the product has variants. |
| images                   | Array        | An array of image objects. |

```php
function getProducts(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetProducts`](../../doc/models/get-products.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productsController = $client->getProductsController();
$apiResponse = $productsController->getProducts(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetProducts:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Product

Fetch a single product object.

**Response Data**\
Response parameters contained within the `data` field **object**:

| Field                         | Data Type    | Description                                                  |
| ----------------------------- | ------------ | ------------------------------------------------------------ |
| id                            | Integer      | The product ID. |
| is_trial_product              | Integer Flag | A flag that determines whether or not the product is a trial product. |
| is_shippable                  | Integer Flag | A flag that determines whether or not the product is shippable. |
| tax_code                      | String       | User-defined tax-code. |
| is_licensed                   | Integer Flag | A flag that determines whether or not the product is a license product. |
| name                          | String       | The product name. |
| description                   | String       | The product description. |
| sku                           | String       | The product SKU identifier. |
| price                         | Numeric      | The product base price. |
| weight                        | Numeric      | The product weight. |
| declared_value                | Numeric      | The product declared value. |
| restocking_fee                | Numeric      | The product restocking fee. |
| cost_of_goods                 | Numeric      | The cost of goods sold. |
| max_quantity                  | Integer      | The maximum quantity allowed for purchase per order. |
| created_at                    | Object       | Nullable creation timestamp object. |
| created_at.date               | String       | The creation timestamp. |
| created_at.timezone_type      | Integer      | The creation timezone type ID. |
| created_at.timezone           | String       | The creation timezone. |
| updated_at                    | Object       | Nullable last updated timestamp object. |
| updated_at.date               | String       | The last updated timestamp. |
| updated_at.timezone_type      | Integer      | The last updated timezone type ID. |
| updated_at.timezone           | String       | The last updated timezone. |
| custom_fields                 | Array        | An array of custom field objects. |
| vertical                      | Object       | The vertical object associated with the product. |
| vertical.id                   | Integer      | The vertical ID. |
| vertical.name                 | String       | The vertical name. |
| category_id                   | Integer      | The category ID. |
| category                      | Object       | The image ID. |
| category.id                   | Integer      | The category object associated with the product. |
| category.name                 | String       | The category name. |
| category.description          | String       | The category description. |
| is_bundle                     | Integer Flag | A flag that determines whether or not the product is a bundle. |
| is_custom_bundle              | Integer Flag | A flag that determines whether or not the product is a custom bundle. |
| shipping_restrictions         | Array        | An array of shipping restriction objects. |
| paired_product_ids            | Array        | An array of paired product IDs. |
| weight_unit                   | Object       | The weight unit type object. |
| weight_unit.id                | Integer      | The weight unit type ID. |
| weight_unit.name              | String       | The weight unit type name. |
| weight_unit.abbreviation      | String       | The weight unit type abbreviation. |
| bundle_type                   | Object       | The bundle type object. |
| bundle_type.id                | Integer      | The bundle type ID. |
| bundle_type.name              | String       | The bundle type name. |
| price_type                    | Object       | The bundle price type object. |
| price_type.id                 | Integer      | The bundle price type ID. |
| price_type.name               | String       | The bundle price type name. |
| bundle_children               | Array        | An array of bundle children objects. |
| bundle_children.\*.quantity   | Integer      | The bundle child quantity. |
| bundle_children.\*.id         | Integer      | The bundle child product ID. |
| bundle_children.\*.product_id | Integer      | The bundle child product ID. |
| bundle_children.\*.name       | String       | The bundle child product name. |
| attributes                    | Array        | An array of product variant attributes. |
| variants                      | Array        | An array of product variant objects. |
| is_variant_enabled            | Integer Flag | A flag that determines whether or not the product has variants. |
| images                        | Array        | An array of image objects. |

```php
function getProduct(string $domain, string $v2Ext, string $productId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetProduct`](../../doc/models/get-product.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$productsController = $client->getProductsController();
$apiResponse = $productsController->getProduct(
    $domain,
    $v2Ext,
    $productId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetProduct:';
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
    "is_trial_product": 0,
    "is_shippable": 0,
    "tax_code": "28675679",
    "is_licensed": 0,
    "id": 45,
    "name": "Test Product Bundle",
    "description": "Test product",
    "sku": "SKU01",
    "price": "27.0000",
    "weight": 12,
    "declared_value": "0.00",
    "restocking_fee": "10.00",
    "cost_of_goods": "8.00",
    "max_quantity": 100,
    "created_at": {
      "date": "2021-09-14 09:10:56",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2021-09-14 09:10:57",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "custom_fields": [],
    "vertical": [],
    "category_id": 18,
    "category": {
      "id": 18,
      "name": "Jamaican Coffee",
      "description": "Coffee from Jamaica"
    },
    "is_bundle": 1,
    "is_custom_bundle": 0,
    "shipping_restrictions": [],
    "paired_product_ids": [
      3,
      4
    ],
    "is_variant_enabled": 0,
    "weight_unit": {
      "id": 1,
      "name": "ounces",
      "abbreviation": "oz"
    },
    "bundle_type": {
      "id": 1,
      "name": "Pre-built"
    },
    "price_type": {
      "id": 1,
      "name": "Fixed"
    },
    "bundle_children": [
      {
        "quantity": 2,
        "id": 5,
        "product_id": 5,
        "name": "FlexTape"
      },
      {
        "quantity": 4,
        "id": 6,
        "product_id": 6,
        "name": "FlexGlue"
      }
    ],
    "attributes": [],
    "variants": [],
    "images": []
  }
}
```


# Update Product

Update an existing product.

**Request Data**\
Request parameters expected during this API call:

| Field                               | Requirement | Default | Data Type    | Description                            |
| ----------------------------------- | ----------- | ------- | ------------ | -------------------------------------- |
| name                                | Optional    | -       | String       | The product name. |
| sku                                 | Optional    | -       | String       | The product SKU identifier |
| category_id                         | Optional    | -       | Integer      | The product category ID. |
| price                               | Optional    | -       | Numeric      | The product price. |
| cost_of_goods                       | Optional    | -       | Numeric      | The cost of goods sold. |
| restocking_fee                      | Optional    | -       | Numeric      | The restocking fee. |
| max_quantity                        | Optional    | -       | Integer      | The maximum quantity allowed per order for the product. |
| description                         | Optional    | -       | String       | the product description. |
| tax_code                            | Optional    | -       | String       | User-defined product tax code. |
| is_taxable                          | Optional    | -       | Integer Flag | A flag that determines whether or not the product is taxable. |
| is_delivery_confirm                 | Optional    | -       | Integer Flag | A flag that determines whether or not delivery confirmation is required. |
| is_signature_confirm                | Optional    | -       | Integer Flag | A flag that determines whether or not signature confirmation is required. |
| is_qty_preserved                    | Optional    | -       | Integer Flag | A flag that determines whether or not quantity is preserved upon rebill. |
| is_collections_enabled              | Optional    | -       | Integer Flag | A flag that determines whether or not this product is eligible for collections. |
| weight                              | Optional    | -       | Numeric      | The product weight. |
| weight_unit_id                      | Optional    | -       | Integer      | The product weight unit ID. |
| bundle                              | Optional    | -       | Object       | (Bundle products only) A product bundle configuration object. |
| bundle.type_id                      | Conditional | -       | Integer      | The product bundle type ID. |
| bundle.price_type_id                | Conditional | -       | Integer      | The product bundle price type ID. |
| bundle.max_items                    | Conditional | -       | Integer      | The maximum items allowed in a bundle. |
| bundle.children                     | Optional    | -       | Array        | An array of product bundle children objects (pre-built bundles). |
| bundle.children.\*.product_id       | Conditional | -       | Integer      | The child product ID. |
| bundle.children.\*.quantity         | Conditional | -       | Integer      | The child product quantity. |
| shipping_restrictions               | Optional    | -       | Array        | An array of shipping restriction objects. |
| shipping_restrictions.\*.country_id | Conditional | -       | Integer      | The shipping restriction country ID. |
| shipping_restrictions.\*.values     | Conditional | -       | Array        | An array of shipping restriction values. |
| shipping_restrictions.\*.values.\*  | Conditional | -       | String       | Shipping restriction value. |
| auto_create_variants                | Optional    | -       | Integer Flag | A flag that determines whether or not to create variants based on the provided attributes. |
| attributes                          | Optional    | -       | Array        | An array of product variant attributes. |
| attributes.\*.name                  | Conditional | -       | String       | Variant attribute name. |
| attributes.\*.options               | Conditional | -       | Array        | An array of variant attribute options. |
| attributes.\*.options.\*            | Conditional | -       | String       | Variant attribute option name. |
| paired_product_ids                  | Optional    | -       | Array        | An array of paired product IDs. |
| paired_product_ids.\*               | Conditional | -       | Integer      | Paired product ID. |

**Response Data**\
Response parameters contained within the `data` field **object**:

| Field                         | Data Type    | Description                                                  |
| ----------------------------- | ------------ | ------------------------------------------------------------ |
| id                            | Integer      | The product ID. |
| is_trial_product              | Integer Flag | A flag that determines whether or not the product is a trial product. |
| is_shippable                  | Integer Flag | A flag that determines whether or not the product is shippable. |
| tax_code                      | String       | User-defined tax-code. |
| is_licensed                   | Integer Flag | A flag that determines whether or not the product is a license product. |
| name                          | String       | The product name. |
| description                   | String       | The product description. |
| sku                           | String       | The product SKU identifier. |
| price                         | Numeric      | The product base price. |
| weight                        | Numeric      | The product weight. |
| declared_value                | Numeric      | The product declared value. |
| restocking_fee                | Numeric      | The product restocking fee. |
| cost_of_goods                 | Numeric      | The cost of goods sold. |
| max_quantity                  | Integer      | The maximum quantity allowed for purchase per order. |
| created_at                    | Object       | Nullable creation timestamp object. |
| created_at.date               | String       | The creation timestamp. |
| created_at.timezone_type      | Integer      | The creation timezone type ID. |
| created_at.timezone           | String       | The creation timezone. |
| updated_at                    | Object       | Nullable last updated timestamp object. |
| updated_at.date               | String       | The last updated timestamp. |
| updated_at.timezone_type      | Integer      | The last updated timezone type ID. |
| updated_at.timezone           | String       | The last updated timezone. |
| custom_fields                 | Array        | An array of custom field objects. |
| vertical                      | Object       | The vertical object associated with the product. |
| vertical.id                   | Integer      | The vertical ID. |
| vertical.name                 | String       | The vertical name. |
| category_id                   | Integer      | The category ID. |
| category                      | Object       | The image ID. |
| category.id                   | Integer      | The category object associated with the product. |
| category.name                 | String       | The category name. |
| category.description          | String       | The category description. |
| is_bundle                     | Integer Flag | A flag that determines whether or not the product is a bundle. |
| is_custom_bundle              | Integer Flag | A flag that determines whether or not the product is a custom bundle. |
| shipping_restrictions         | Array        | An array of shipping restriction objects. |
| paired_product_ids            | Array        | An array of paired product IDs. |
| weight_unit                   | Object       | The weight unit type object. |
| weight_unit.id                | Integer      | The weight unit type ID. |
| weight_unit.name              | String       | The weight unit type name. |
| weight_unit.abbreviation      | String       | The weight unit type abbreviation. |
| bundle_type                   | Object       | The bundle type object. |
| bundle_type.id                | Integer      | The bundle type ID. |
| bundle_type.name              | String       | The bundle type name. |
| price_type                    | Object       | The bundle price type object. |
| price_type.id                 | Integer      | The bundle price type ID. |
| price_type.name               | String       | The bundle price type name. |
| bundle_children               | Array        | An array of bundle children objects. |
| bundle_children.\*.quantity   | Integer      | The bundle child quantity. |
| bundle_children.\*.id         | Integer      | The bundle child product ID. |
| bundle_children.\*.product_id | Integer      | The bundle child product ID. |
| bundle_children.\*.name       | String       | The bundle child product name. |
| attributes                    | Array        | An array of product variant attributes. |
| variants                      | Array        | An array of product variant objects. |
| is_variant_enabled            | Integer Flag | A flag that determines whether or not the product has variants. |
| images                        | Array        | An array of image objects. |

```php
function updateProduct(
    UpdateProductRequest $body,
    string $domain,
    string $v2Ext,
    string $productId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateProductRequest`](../../doc/models/update-product-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateProduct`](../../doc/models/update-product.md).

## Example Usage

```php
$body = UpdateProductRequestBuilder::init(
    '20.00'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$productsController = $client->getProductsController();
$apiResponse = $productsController->updateProduct(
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
    echo 'UpdateProduct:';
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
    "is_trial_product": 0,
    "is_shippable": 0,
    "tax_code": "28675679",
    "is_licensed": 0,
    "id": 45,
    "name": "Cool Product",
    "description": "Test product",
    "sku": "SKU01099",
    "price": "27.7700",
    "weight": 12,
    "declared_value": "0.00",
    "restocking_fee": "10.00",
    "cost_of_goods": "8.00",
    "max_quantity": 100,
    "created_at": {
      "date": "2021-09-14 09:10:56",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "updated_at": {
      "date": "2021-09-14 09:48:53",
      "timezone_type": 3,
      "timezone": "America/New_York"
    },
    "custom_fields": [],
    "vertical": [],
    "category_id": 18,
    "category": {
      "id": 18,
      "name": "Jamaican Coffee",
      "description": "Coffee from Jamaica"
    },
    "is_bundle": 1,
    "is_custom_bundle": 0,
    "shipping_restrictions": [],
    "paired_product_ids": [
      3,
      4
    ],
    "is_variant_enabled": 0,
    "weight_unit": {
      "id": 1,
      "name": "ounces",
      "abbreviation": "oz"
    },
    "bundle_type": {
      "id": 1,
      "name": "Pre-built"
    },
    "price_type": {
      "id": 1,
      "name": "Fixed"
    },
    "bundle_children": [
      {
        "quantity": 2,
        "id": 5,
        "product_id": 5,
        "name": "FlexTape"
      },
      {
        "quantity": 4,
        "id": 6,
        "product_id": 6,
        "name": "FlexGlue"
      }
    ],
    "attributes": [],
    "variants": [],
    "images": []
  }
}
```


# Delete Product

Delete a product.

**Response Data**\
No data is returned. Look for a standard standard `SUCCESS` indicator in the `status` field.

```php
function deleteProduct(string $domain, string $v2Ext, string $productId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteProduct`](../../doc/models/delete-product.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$productsController = $client->getProductsController();
$apiResponse = $productsController->deleteProduct(
    $domain,
    $v2Ext,
    $productId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteProduct:';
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


# Get Product Custom Fields

Fetch a list of all custom fields created for products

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
function getProductCustomFields(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetProductCustomFields`](../../doc/models/get-product-custom-fields.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productsController = $client->getProductsController();
$apiResponse = $productsController->getProductCustomFields(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetProductCustomFields:';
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
      "id": 3,
      "field_type_id": 1,
      "name": "shade",
      "token_key": "shade",
      "is_multi": 0,
      "options": [],
      "type_id": 3
    }
  ],
  "first_page_url": "http://marv.dev4.sticky.io/dev03/api/v2/custom_fields/products?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://marv.dev4.sticky.io/dev03/api/v2/custom_fields/products?page=1",
  "next_page_url": null,
  "path": "http://marv.dev4.sticky.io/dev03/api/v2/custom_fields/products",
  "per_page": 100,
  "prev_page_url": null,
  "to": 1,
  "total": 1
}
```


# Add Custom Field Values

Attach an existing product's custom fields and assign values for them to the product.

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| custom_fields | Required | - | Array | Array of custom fields.
| custom_fields.\*.id | Required | - | Integer | The custom field ID.
| custom_fields.\*.value | Required | - | String | The custom field desired value.

```php
function addCustomFieldValues(
    AddCustomFieldValuesRequestAddCustomFieldValues1 $body,
    string $domain,
    string $v2Ext,
    string $productId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddCustomFieldValuesRequestAddCustomFieldValues1`](../../doc/models/add-custom-field-values-request-add-custom-field-values-1.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddCustomFieldValues`](../../doc/models/add-custom-field-values.md).

## Example Usage

```php
$body = AddCustomFieldValuesRequestAddCustomFieldValues1Builder::init(
    [
        CustomFieldAddCustomFieldValuesRequest2Builder::init(
            65,
            790
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$productsController = $client->getProductsController();
$apiResponse = $productsController->addCustomFieldValues(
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

**Note: Any Custom Field Values that are NOT included in the Update payload WILL be DELETED**

Update custom fields list that attached to the product .

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| custom_fields | Required | - | Array | Array of custom fields.
| custom_fields.\*.id | Required | - | Integer | The custom field ID.
| custom_fields.\*.value | Required | - | String | The custom field desired value.

```php
function updateCustomFieldValues(
    UpdateCustomFieldValuesRequestUpdateCustomFieldValues1 $body,
    string $domain,
    string $v2Ext,
    string $productId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateCustomFieldValuesRequestUpdateCustomFieldValues1`](../../doc/models/update-custom-field-values-request-update-custom-field-values-1.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateCustomFieldValues`](../../doc/models/update-custom-field-values.md).

## Example Usage

```php
$body = UpdateCustomFieldValuesRequestUpdateCustomFieldValues1Builder::init(
    [
        CustomFieldUpdateCustomFieldValuesRequest2Builder::init(
            65,
            186
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$productsController = $client->getProductsController();
$apiResponse = $productsController->updateCustomFieldValues(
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

Delete an existing custom field from the list attached to the product

```php
function deleteCustomFieldValues(
    string $domain,
    string $v2Ext,
    string $productId,
    string $customFieldId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `customFieldId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteCustomFieldValues`](../../doc/models/delete-custom-field-values.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$customFieldId = 'custom_field_id2';

$productsController = $client->getProductsController();
$apiResponse = $productsController->deleteCustomFieldValues(
    $domain,
    $v2Ext,
    $productId,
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


# Get Assigned Product License Keys

```php
function getAssignedProductLicenseKeys(string $domain, string $v2Ext, string $productId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetAssignedProductLicenseKeys`](../../doc/models/get-assigned-product-license-keys.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$productsController = $client->getProductsController();
$apiResponse = $productsController->getAssignedProductLicenseKeys(
    $domain,
    $v2Ext,
    $productId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetAssignedProductLicenseKeys:';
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
      "key": "123456klolp",
      "product_id": 78,
      "status_id": 2,
      "held_at": "2019-02-04 12:37:32",
      "created_at": "2019-02-04 12:27:11",
      "status_name": "Assigned"
    }
  ],
  "first_page_url": "http://ricardo.dev2.limelightcrm.com/cloud/api/v2/products/78/licenses?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://ricardo.dev2.limelightcrm.com/cloud/api/v2/products/78/licenses?page=1",
  "next_page_url": null,
  "path": "http://ricardo.dev2.limelightcrm.com/cloud/api/v2/products/78/licenses",
  "per_page": 15,
  "prev_page_url": null,
  "to": 4,
  "total": 4
}
```


# Get Unassigned Product License Keys

```php
function getUnassignedProductLicenseKeys(string $domain, string $v2Ext, string $productId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetUnassignedProductLicenseKeys`](../../doc/models/get-unassigned-product-license-keys.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$productsController = $client->getProductsController();
$apiResponse = $productsController->getUnassignedProductLicenseKeys(
    $domain,
    $v2Ext,
    $productId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetUnassignedProductLicenseKeys:';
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
      "id": 2,
      "key": "1234asdf",
      "product_id": 78,
      "status_id": 0,
      "order_id": null,
      "held_at": null,
      "created_at": "2019-02-04 12:36:51",
      "status_name": "New"
    },
    {
      "id": 3,
      "key": "asdaf123213",
      "product_id": 78,
      "status_id": 0,
      "order_id": null,
      "held_at": null,
      "created_at": "2019-02-04 12:37:01",
      "status_name": "New"
    },
    {
      "id": 4,
      "key": "1235645asdasdasd",
      "product_id": 78,
      "status_id": 0,
      "order_id": null,
      "held_at": null,
      "created_at": "2019-02-04 12:37:09",
      "status_name": "New"
    }
  ],
  "first_page_url": "http://ricardo.dev2.limelightcrm.com/cloud/api/v2/products/78/licenses/unassigned?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://ricardo.dev2.limelightcrm.com/cloud/api/v2/products/78/licenses/unassigned?page=1",
  "next_page_url": null,
  "path": "http://ricardo.dev2.limelightcrm.com/cloud/api/v2/products/78/licenses/unassigned",
  "per_page": 15,
  "prev_page_url": null,
  "to": 3,
  "total": 3
}
```

