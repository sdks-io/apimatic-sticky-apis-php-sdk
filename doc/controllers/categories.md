# Categories

Product Categories. The API Permissions used for these routes are the same as the Product permissions

```php
$categoriesController = $client->getCategoriesController();
```

## Class Name

`CategoriesController`

## Methods

* [Add Category](../../doc/controllers/categories.md#add-category)
* [Update Category](../../doc/controllers/categories.md#update-category)
* [Get Category](../../doc/controllers/categories.md#get-category)
* [Delete Category](../../doc/controllers/categories.md#delete-category)
* [Get Categories](../../doc/controllers/categories.md#get-categories)


# Add Category

Add a product category.

**Request Data**\
Request parameters expected during this API call:

| Field       | Requirement | Default | Data Type | Description                            |
| ----------- | ----------- | ------- | --------- | -------------------------------------- |
| name        | Required    | -       | String    | The category name. |
| description | Optional    | -       | String    | The category description (maximum 1000 characters). |

**Response Data**\
Response parameters contained within the `data` field **object**:

| Field         | Data Type | Description                                        |
| ------------- | --------- | -------------------------------------------------- |
| id            | Integer   | The category ID.                                   |
| name          | String    | The category name.                                 |
| description   | String    | The category description.                          |
| product_count | Integer   | The number of products associated to the category. |
| created_by    | String    | User name that created the category.               |
| updated_by    | String    | User name that last updated the category.          |

```php
function addCategory(AddCategoryRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddCategoryRequest`](../../doc/models/add-category-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddCategory`](../../doc/models/add-category.md).

## Example Usage

```php
$body = AddCategoryRequestBuilder::init(
    'Category Name',
    'This is where the description goes'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$categoriesController = $client->getCategoriesController();
$apiResponse = $categoriesController->addCategory(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AddCategory:';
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
    "name": "Category Name",
    "description": "This is where the description goes",
    "product_count": 0,
    "created_by": "sticky.io",
    "updated_by": null
  }
}
```


# Update Category

Update an existing product category.

**Request Data**\
Request parameters expected during this API call:

| Field       | Requirement | Default | Data Type | Description                            |
| ----------- | ----------- | ------- | --------- | -------------------------------------- |
| name        | Required    | -       | String    | The category name. |
| description | Optional    | -       | String    | The category description (maximum 1000 characters). |

**Response Data**\
Response parameters contained within the `data` field **object**:

| Field         | Data Type | Description                                        |
| ------------- | --------- | -------------------------------------------------- |
| id            | Integer   | The category ID.                                   |
| name          | String    | The category name.                                 |
| description   | String    | The category description.                          |
| product_count | Integer   | The number of products associated to the category. |
| created_by    | String    | User name that created the category.               |
| updated_by    | String    | User name that last updated the category.          |

```php
function updateCategory(
    UpdateCategoryRequest $body,
    string $domain,
    string $v2Ext,
    string $categoryId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateCategoryRequest`](../../doc/models/update-category-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `categoryId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateCategory`](../../doc/models/update-category.md).

## Example Usage

```php
$body = UpdateCategoryRequestBuilder::init(
    'Updated Name',
    'This is where your updated description goes'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$categoryId = 'category_id8';

$categoriesController = $client->getCategoriesController();
$apiResponse = $categoriesController->updateCategory(
    $body,
    $domain,
    $v2Ext,
    $categoryId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateCategory:';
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
    "name": "Updated Name",
    "description": "This is where your updated description goes",
    "product_count": 52,
    "created_by": "sticky.io",
    "updated_by": "sticky.io"
  }
}
```


# Get Category

Fetch a list of product categories.

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field         | Data Type | Description                                        |
| ------------- | --------- | -------------------------------------------------- |
| id            | Integer   | The category ID.                                   |
| name          | String    | The category name.                                 |
| description   | String    | The category description.                          |
| product_count | Integer   | The number of products associated to the category. |
| created_by    | String    | User name that created the category.               |
| updated_by    | String    | User name that last updated the category.          |

```php
function getCategory(string $domain, string $v2Ext, string $categoryId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `categoryId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetCategory`](../../doc/models/get-category.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$categoryId = 'category_id8';

$categoriesController = $client->getCategoriesController();
$apiResponse = $categoriesController->getCategory(
    $domain,
    $v2Ext,
    $categoryId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetCategory:';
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
      "id": 5,
      "name": "Cuban Coffee",
      "description": "All of our cuban coffee products",
      "product_count": 4,
      "created_by": "sticky.io",
      "updated_by": null
    },
    {
      "id": 6,
      "name": "Jamaican Coffee",
      "description": "Coffee from Jamaica",
      "product_count": 0,
      "created_by": "sticky.io",
      "updated_by": null
    },
    {
      "id": 7,
      "name": "Mexican Coffee",
      "description": "Coffee from mexico",
      "product_count": 0,
      "created_by": "sticky.io",
      "updated_by": null
    }
  ],
  "first_page_url": "http://dnvbdemo.sticky.io/api/v2/categories?page=1",
  "from": 1,
  "last_page": 2,
  "last_page_url": "http://dnvbdemo.sticky.io/api/v2/categories?page=2",
  "next_page_url": "http://dnvbdemo.sticky.io/api/v2/categories?page=2",
  "path": "http://dnvbdemo.sticky.io/api/v2/categories",
  "per_page": 15,
  "prev_page_url": null,
  "to": 15,
  "total": 19
}
```


# Delete Category

Delete a product category.

**Note** A category can *not* be deleted if products are attached.

**Response Data**\
No data is returned. Look for a standard standard `SUCCESS` indicator in the `status` field.

```php
function deleteCategory(string $domain, string $v2Ext, string $categoryId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `categoryId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteCategory`](../../doc/models/delete-category.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$categoryId = 'category_id8';

$categoriesController = $client->getCategoriesController();
$apiResponse = $categoriesController->deleteCategory(
    $domain,
    $v2Ext,
    $categoryId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteCategory:';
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


# Get Categories

Fetch a list of product categories.

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field         | Data Type | Description                                        |
| ------------- | --------- | -------------------------------------------------- |
| id            | Integer   | The category ID.                                   |
| name          | String    | The category name.                                 |
| description   | String    | The category description.                          |
| product_count | Integer   | The number of products associated to the category. |
| created_by    | String    | User name that created the category.               |
| updated_by    | String    | User name that last updated the category.          |

```php
function getCategories(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetCategories`](../../doc/models/get-categories.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$categoriesController = $client->getCategoriesController();
$apiResponse = $categoriesController->getCategories(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetCategories:';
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
      "id": 5,
      "name": "Cuban Coffee",
      "description": "All of our cuban coffee products",
      "product_count": 4,
      "created_by": "sticky.io",
      "updated_by": null
    },
    {
      "id": 6,
      "name": "Jamaican Coffee",
      "description": "Coffee from Jamaica",
      "product_count": 0,
      "created_by": "sticky.io",
      "updated_by": null
    },
    {
      "id": 7,
      "name": "Mexican Coffee",
      "description": "Coffee from mexico",
      "product_count": 0,
      "created_by": "sticky.io",
      "updated_by": null
    }
  ],
  "first_page_url": "http://dnvbdemo.sticky.io/api/v2/categories?page=1",
  "from": 1,
  "last_page": 2,
  "last_page_url": "http://dnvbdemo.sticky.io/api/v2/categories?page=2",
  "next_page_url": "http://dnvbdemo.sticky.io/api/v2/categories?page=2",
  "path": "http://dnvbdemo.sticky.io/api/v2/categories",
  "per_page": 15,
  "prev_page_url": null,
  "to": 15,
  "total": 19
}
```

