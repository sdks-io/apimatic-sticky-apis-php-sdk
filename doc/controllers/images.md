# Images

```php
$imagesController = $client->getImagesController();
```

## Class Name

`ImagesController`

## Methods

* [Upload Image](../../doc/controllers/images.md#upload-image)
* [Create Image](../../doc/controllers/images.md#create-image)
* [List Images](../../doc/controllers/images.md#list-images)
* [Get Image](../../doc/controllers/images.md#get-image)
* [Get Product Image](../../doc/controllers/images.md#get-product-image)
* [Get Product Images](../../doc/controllers/images.md#get-product-images)
* [Detach Product Image](../../doc/controllers/images.md#detach-product-image)
* [Set Product Images](../../doc/controllers/images.md#set-product-images)
* [Attach Product Images](../../doc/controllers/images.md#attach-product-images)
* [Update Product Images](../../doc/controllers/images.md#update-product-images)
* [Attach Variant Images](../../doc/controllers/images.md#attach-variant-images)
* [Get Variant Images](../../doc/controllers/images.md#get-variant-images)
* [Get Variant Image](../../doc/controllers/images.md#get-variant-image)
* [Detach Variant Image](../../doc/controllers/images.md#detach-variant-image)
* [Set Variant Images](../../doc/controllers/images.md#set-variant-images)
* [Update Variant Images](../../doc/controllers/images.md#update-variant-images)


# Upload Image

Creates a new Image, it expects a file for image, if you want to use an URL see
`POST Create Image` method

```php
function uploadImage(FileWrapper $image, string $alias, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `image` | `FileWrapper` | Form, Required | - |
| `alias` | `string` | Form, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$image = FileWrapper::createFromPath('dummy_file');

$alias = 'activepub66';

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->uploadImage(
    $image,
    $alias,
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


# Create Image

Creates a new Image, it expects an URL for image, if you want to upload the file see
`POST Upload Image` method

```php
function createImage(string $image, string $alias, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `image` | `string` | Query, Required | The image URL |
| `alias` | `string` | Query, Required | The image alias |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$image = 'https://pbs.twimg.com/profile_images/1216813945408966663/vkVajfRz_400x400.jpg';

$alias = 'google-logo';

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->createImage(
    $image,
    $alias,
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


# List Images

Fetch all the images for the given parameters (all if none supplied)

**Response Data**\
Response parameters expected in the object contained within the `data` field **array**:

| Field                              | Data Type    | Description                                                                 |
| ---------------------------------- | ------------ | --------------------------------------------------------------------------- |
| id                                 | Integer      | The image id.                                                           |
| uuid                            | String      | The image uuid.                               |
| alias                              | String       | The image alias.                                          |                              |
| created_at                         | String       | A timestamp that represents when the image was created.                 |
| updated_at                         | String       | A timestamp that represents when the image was last updated.            |
| path                               | String       | The image accesible path.                                  |
| is_default                            | Boolean      | Whether the image is the default one for a product or not.                                               |
| is_default_email                          | Boolean       | Whether the image is the default one for emailing or not.                                                    |

```php
function listImages(string $searchUpdatedAt, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `searchUpdatedAt` | `string` | Query, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$searchUpdatedAt = Liquid error: Value cannot be null. (Parameter 'key');

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->listImages(
    $searchUpdatedAt,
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


# Get Image

Fetch the image for the given id or uuid

**Response Data**\
Response parameters expected in the object contained within the `data` field **object**:

| Field                              | Data Type    | Description                                                                 |
| ---------------------------------- | ------------ | --------------------------------------------------------------------------- |
| id                                 | Integer      | The image id.                                                           |
| uuid                            | String      | The image uuid.                               |
| alias                              | String       | The image alias.                                          |                              |
| created_at                         | String       | A timestamp that represents when the image was created.                 |
| updated_at                         | String       | A timestamp that represents when the image was last updated.            |
| path                               | String       | The image accesible path.                                  |
| is_default                            | Boolean      | Whether the image is the default one for a product or not.                                               |
| is_default_email                          | Boolean       | Whether the image is the default one for emailing or not.                                                    |

```php
function getImage(string $domain, string $v2Ext, string $imageId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `imageId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$imageId = 'image_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->getImage(
    $domain,
    $v2Ext,
    $imageId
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


# Get Product Image

Fetch a single image associated with a product.

**Response Data**\
Response parameters contained within the `data` field **object**:

| Field            | Data Type    | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               | Integer      | The image ID.                                                |
| uuid             | String       | The image UUID.                                              |
| alias            | String       | The image alias.                                             |
| created_at       | String       | A timestamp that represents when the image was created.      |
| updated_at       | String       | A timestamp that represents when the image was last updated. |
| path             | String       | The full image path.                                         |
| is_default       | Integer Flag | A flag that determines whether or not the image is the default selected for its associated product. |
| is_default_email | Integer Flag | A flag that determines whether or not the image is the defaule selected in email notifications when this product is ordered. |

```php
function getProductImage(string $domain, string $v2Ext, string $productId, string $imageId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `imageId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetProductImage`](../../doc/models/get-product-image.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$imageId = 'image_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->getProductImage(
    $domain,
    $v2Ext,
    $productId,
    $imageId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetProductImage:';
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
    "uuid": "0812ebdf-ec1c-4702-921f-69772295247b",
    "alias": "google-logo",
    "created_at": "2021-09-13T14:25:41.000000Z",
    "updated_at": "2021-09-13T14:25:41.000000Z",
    "path": "https://pbs.twimg.com/profile_images/1216813945408966663/vkVajfRz_400x400.jpg",
    "is_default": 0,
    "is_default_email": 0
  }
}
```


# Get Product Images

Fetch a list of images associated with a product.

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type    | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               | Integer      | The image ID.                                                |
| uuid             | String       | The image UUID.                                              |
| alias            | String       | The image alias.                                             |
| created_at       | String       | A timestamp that represents when the image was created.      |
| updated_at       | String       | A timestamp that represents when the image was last updated. |
| path             | String       | The full image path.                                         |
| is_default       | Integer Flag | A flag that determines whether or not the image is the default selected for its associated product. |
| is_default_email | Integer Flag | A flag that determines whether or not the image is the default selected in email notifications when this product is ordered. |

```php
function getProductImages(string $domain, string $v2Ext, string $productId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetProductImages`](../../doc/models/get-product-images.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->getProductImages(
    $domain,
    $v2Ext,
    $productId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetProductImages:';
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
      "uuid": "0812ebdf-ec1c-4702-921f-69772295247b",
      "alias": "google-logo",
      "created_at": "2021-09-13T14:25:41.000000Z",
      "updated_at": "2021-09-13T14:25:41.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    },
    {
      "id": 6,
      "uuid": "a90b37c8-e159-4eda-897e-96837b607a9d",
      "alias": "google-logo6",
      "created_at": "2021-09-13T14:26:45.000000Z",
      "updated_at": "2021-09-13T14:26:45.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-6/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    }
  ]
}
```


# Detach Product Image

Detach a single image from a product.

**Response Data**\
No data is returned. Look for a standard standard `SUCCESS` indicator in the `status` field.

```php
function detachProductImage(string $domain, string $v2Ext, string $productId, string $imageId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `imageId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DetachProductImage`](../../doc/models/detach-product-image.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$imageId = 'image_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->detachProductImage(
    $domain,
    $v2Ext,
    $productId,
    $imageId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DetachProductImage:';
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


# Set Product Images

Attach images to product **only** if none present.

**NOTE**: If images already exist on this product, you must use the `Attach Product Images` method.

**Request Data**\
Request parameters expected during this API call:

| Field     | Requirement | Default | Data Type    | Description                           |
| --------- | ----------- | ------- | ------------ | ------------------------------------- |
| image_ids | Required    | -       | Array        | An array of image IDs or image UUIDs. |

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type    | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               | Integer      | The image ID.                                                |
| uuid             | String       | The image UUID.                                              |
| alias            | String       | The image alias.                                             |
| created_at       | String       | A timestamp that represents when the image was created.      |
| updated_at       | String       | A timestamp that represents when the image was last updated. |
| path             | String       | The full image path.                                         |
| is_default       | Integer Flag | A flag that determines whether or not the image is the default selected for its associated product. |
| is_default_email | Integer Flag | A flag that determines whether or not the image is the default selected in email notifications when this product is ordered. |

```php
function setProductImages(
    SetProductImagesRequest $body,
    string $domain,
    string $v2Ext,
    string $productId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SetProductImagesRequest`](../../doc/models/set-product-images-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SetProductImages`](../../doc/models/set-product-images.md).

## Example Usage

```php
$body = SetProductImagesRequestBuilder::init(
    [
        1,
        2,
        3,
        '43d3daf7-c069-40e8-9ab1-886b0a9a2a08'
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->setProductImages(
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
    echo 'SetProductImages:';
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
      "uuid": "0812ebdf-ec1c-4702-921f-69772295247b",
      "alias": "google-logo",
      "created_at": "2021-09-13T14:25:41.000000Z",
      "updated_at": "2021-09-13T14:25:41.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    },
    {
      "id": 6,
      "uuid": "a90b37c8-e159-4eda-897e-96837b607a9d",
      "alias": "google-logo6",
      "created_at": "2021-09-13T14:26:45.000000Z",
      "updated_at": "2021-09-13T14:26:45.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-6/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    }
  ]
}
```


# Attach Product Images

Append image relationships to product, maintaining existing relationships.

**Request Data**\
Request parameters expected during this API call:

| Field     | Requirement | Default | Data Type    | Description                           |
| --------- | ----------- | ------- | ------------ | ------------------------------------- |
| image_ids | Required    | -       | Array        | An array of image IDs or image UUIDs. |

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type    | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               | Integer      | The image ID.                                                |
| uuid             | String       | The image UUID.                                              |
| alias            | String       | The image alias.                                             |
| created_at       | String       | A timestamp that represents when the image was created.      |
| updated_at       | String       | A timestamp that represents when the image was last updated. |
| path             | String       | The full image path.                                         |
| is_default       | Integer Flag | A flag that determines whether or not the image is the default selected for its associated product. |
| is_default_email | Integer Flag | A flag that determines whether or not the image is the default selected in email notifications when this product is ordered. |

```php
function attachProductImages(
    AttachProductImagesRequest $body,
    string $domain,
    string $v2Ext,
    string $productId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AttachProductImagesRequest`](../../doc/models/attach-product-images-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AttachProductImages`](../../doc/models/attach-product-images.md).

## Example Usage

```php
$body = AttachProductImagesRequestBuilder::init(
    [
        1,
        2,
        3,
        '43d3daf7-c069-40e8-9ab1-886b0a9a2a08'
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->attachProductImages(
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
    echo 'AttachProductImages:';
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
      "id": 3,
      "uuid": "7f794feb-df1d-4b93-94bf-6db3d67abdf0",
      "alias": "google-logo3",
      "created_at": "2021-09-13T14:26:19.000000Z",
      "updated_at": "2021-09-13T14:26:19.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-3/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    },
    {
      "id": 2,
      "uuid": "d996c850-d124-4b29-87c9-fcfc74c37efe",
      "alias": "google-logo2",
      "created_at": "2021-09-13T14:26:03.000000Z",
      "updated_at": "2021-09-13T14:26:03.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-2/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    }
  ]
}
```


# Update Product Images

Detach existing images from a product and attach requested images.

**Request Data**\
Request parameters expected during this API call:

| Field     | Requirement | Default | Data Type    | Description                           |
| --------- | ----------- | ------- | ------------ | ------------------------------------- |
| image_ids | Required    | -       | Array        | An array of image IDs or image UUIDs. |

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type    | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               | Integer      | The image ID.                                                |
| uuid             | String       | The image UUID.                                              |
| alias            | String       | The image alias.                                             |
| created_at       | String       | A timestamp that represents when the image was created.      |
| updated_at       | String       | A timestamp that represents when the image was last updated. |
| path             | String       | The full image path.                                         |
| is_default       | Integer Flag | A flag that determines whether or not the image is the default selected for its associated product. |
| is_default_email | Integer Flag | A flag that determines whether or not the image is the defaule selected in email notifications when this product is ordered. |

```php
function updateProductImages(
    UpdateProductImagesRequest $body,
    string $domain,
    string $v2Ext,
    string $productId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateProductImagesRequest`](../../doc/models/update-product-images-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateProductImages`](../../doc/models/update-product-images.md).

## Example Usage

```php
$body = UpdateProductImagesRequestBuilder::init(
    [
        1,
        2,
        3,
        '43d3daf7-c069-40e8-9ab1-886b0a9a2a08'
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->updateProductImages(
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
    echo 'UpdateProductImages:';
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
      "id": 5,
      "uuid": "73c17b54-72dc-493d-b3e0-5655cea1c1ce",
      "alias": "google-logo5",
      "created_at": "2021-09-13T14:26:34.000000Z",
      "updated_at": "2021-09-13T14:26:34.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-5/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    },
    {
      "id": 4,
      "uuid": "470d196e-b9ff-46e0-bb85-c707621c66d0",
      "alias": "google-logo4",
      "created_at": "2021-09-13T14:26:27.000000Z",
      "updated_at": "2021-09-13T14:26:27.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-4/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    }
  ]
}
```


# Attach Variant Images

Append image relationships to product variant, maintaining existing relationships.

**Request Data**\
Request parameters expected during this API call:

| Field     | Requirement | Default | Data Type    | Description                           |
| --------- | ----------- | ------- | ------------ | ------------------------------------- |
| image_ids | Required    | -       | Array        | An array of image IDs or image UUIDs. |

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type    | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               | Integer      | The image ID.                                                |
| uuid             | String       | The image UUID.                                              |
| alias            | String       | The image alias.                                             |
| created_at       | String       | A timestamp that represents when the image was created.      |
| updated_at       | String       | A timestamp that represents when the image was last updated. |
| path             | String       | The full image path.                                         |
| is_default       | Integer Flag | A flag that determines whether or not the image is the default selected for its associated product variant. |
| is_default_email | Integer Flag | A flag that determines whether or not the image is the default selected in email notifications when this product variant is ordered. |

```php
function attachVariantImages(
    AttachVariantImagesRequest $body,
    string $domain,
    string $v2Ext,
    string $productId,
    string $variantId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AttachVariantImagesRequest`](../../doc/models/attach-variant-images-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `variantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AttachVariantImages`](../../doc/models/attach-variant-images.md).

## Example Usage

```php
$body = AttachVariantImagesRequestBuilder::init(
    [
        1,
        2,
        3,
        '43d3daf7-c069-40e8-9ab1-886b0a9a2a08'
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantId = 'variant_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->attachVariantImages(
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
    echo 'AttachVariantImages:';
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
      "id": 3,
      "uuid": "7f794feb-df1d-4b93-94bf-6db3d67abdf0",
      "alias": "google-logo3",
      "created_at": "2021-09-13T14:26:19.000000Z",
      "updated_at": "2021-09-13T14:26:19.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-3/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    },
    {
      "id": 2,
      "uuid": "d996c850-d124-4b29-87c9-fcfc74c37efe",
      "alias": "google-logo2",
      "created_at": "2021-09-13T14:26:03.000000Z",
      "updated_at": "2021-09-13T14:26:03.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-2/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    }
  ]
}
```


# Get Variant Images

Fetch a list of images associated with a product variant.

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type    | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               | Integer      | The image ID.                                                |
| uuid             | String       | The image UUID.                                              |
| alias            | String       | The image alias.                                             |
| created_at       | String       | A timestamp that represents when the image was created.      |
| updated_at       | String       | A timestamp that represents when the image was last updated. |
| path             | String       | The full image path.                                         |
| is_default       | Integer Flag | A flag that determines whether or not the image is the default selected for its associated product variant. |
| is_default_email | Integer Flag | A flag that determines whether or not the image is the default selected in email notifications when this product variant is ordered. |

```php
function getVariantImages(string $domain, string $v2Ext, string $productId, string $variantId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `variantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetVariantImages`](../../doc/models/get-variant-images.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantId = 'variant_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->getVariantImages(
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
    echo 'GetVariantImages:';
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
      "uuid": "0812ebdf-ec1c-4702-921f-69772295247b",
      "alias": "google-logo",
      "created_at": "2021-09-13T14:25:41.000000Z",
      "updated_at": "2021-09-13T14:25:41.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    },
    {
      "id": 6,
      "uuid": "a90b37c8-e159-4eda-897e-96837b607a9d",
      "alias": "google-logo6",
      "created_at": "2021-09-13T14:26:45.000000Z",
      "updated_at": "2021-09-13T14:26:45.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-6/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    }
  ]
}
```


# Get Variant Image

Fetch a single image associated with a product variant.

**Response Data**\
Response parameters contained within the `data` field **object**:

| Field            | Data Type    | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               | Integer      | The image ID.                                                |
| uuid             | String       | The image UUID.                                              |
| alias            | String       | The image alias.                                             |
| created_at       | String       | A timestamp that represents when the image was created.      |
| updated_at       | String       | A timestamp that represents when the image was last updated. |
| path             | String       | The full image path.                                         |
| is_default       | Integer Flag | A flag that determines whether or not the image is the default selected for its associated product variant. |
| is_default_email | Integer Flag | A flag that determines whether or not the image is the default selected in email notifications when this product variant is ordered. |

```php
function getVariantImage(
    string $domain,
    string $v2Ext,
    string $productId,
    string $variantId,
    string $imageId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `variantId` | `string` | Template, Required | - |
| `imageId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetVariantImage`](../../doc/models/get-variant-image.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantId = 'variant_id4';

$imageId = 'image_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->getVariantImage(
    $domain,
    $v2Ext,
    $productId,
    $variantId,
    $imageId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetVariantImage:';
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
    "id": 6,
    "uuid": "a90b37c8-e159-4eda-897e-96837b607a9d",
    "alias": "google-logo6",
    "created_at": "2021-09-13T14:26:45.000000Z",
    "updated_at": "2021-09-13T14:26:45.000000Z",
    "path": "https://pbs.twimg.com/profile_images/1216813945408966663-6/vkVajfRz_400x400.jpg",
    "is_default": 0,
    "is_default_email": 0
  }
}
```


# Detach Variant Image

Detach a single image from a product variant.

**Response Data**\
No data is returned. Look for a standard standard `SUCCESS` indicator in the `status` field.

```php
function detachVariantImage(
    string $domain,
    string $v2Ext,
    string $productId,
    string $variantId,
    string $imageId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `variantId` | `string` | Template, Required | - |
| `imageId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DetachVariantImage`](../../doc/models/detach-variant-image.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantId = 'variant_id4';

$imageId = 'image_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->detachVariantImage(
    $domain,
    $v2Ext,
    $productId,
    $variantId,
    $imageId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DetachVariantImage:';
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


# Set Variant Images

Attach images to product variant **only** if none present.

**NOTE**: If images already exist on this product variant, you must use the `Attach Variant Images` method.

**Request Data**\
Request parameters expected during this API call:

| Field     | Requirement | Default | Data Type    | Description                           |
| --------- | ----------- | ------- | ------------ | ------------------------------------- |
| image_ids | Required    | -       | Array        | An array of image IDs or image UUIDs. |

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type    | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               | Integer      | The image ID.                                                |
| uuid             | String       | The image UUID.                                              |
| alias            | String       | The image alias.                                             |
| created_at       | String       | A timestamp that represents when the image was created.      |
| updated_at       | String       | A timestamp that represents when the image was last updated. |
| path             | String       | The full image path.                                         |
| is_default       | Integer Flag | A flag that determines whether or not the image is the default selected for its associated product variant. |
| is_default_email | Integer Flag | A flag that determines whether or not the image is the default selected in email notifications when this product variant is ordered. |

```php
function setVariantImages(
    SetVariantImagesRequest $body,
    string $domain,
    string $v2Ext,
    string $productId,
    string $variantId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SetVariantImagesRequest`](../../doc/models/set-variant-images-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `variantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SetVariantImages`](../../doc/models/set-variant-images.md).

## Example Usage

```php
$body = SetVariantImagesRequestBuilder::init(
    [
        1,
        2,
        3,
        '43d3daf7-c069-40e8-9ab1-886b0a9a2a08'
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantId = 'variant_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->setVariantImages(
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
    echo 'SetVariantImages:';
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
      "uuid": "0812ebdf-ec1c-4702-921f-69772295247b",
      "alias": "google-logo",
      "created_at": "2021-09-13T14:25:41.000000Z",
      "updated_at": "2021-09-13T14:25:41.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    },
    {
      "id": 6,
      "uuid": "a90b37c8-e159-4eda-897e-96837b607a9d",
      "alias": "google-logo6",
      "created_at": "2021-09-13T14:26:45.000000Z",
      "updated_at": "2021-09-13T14:26:45.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-6/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    }
  ]
}
```


# Update Variant Images

Detach existing images from a product variant and attach requested images.

**Request Data**\
Request parameters expected during this API call:

| Field     | Requirement | Default | Data Type    | Description                           |
| --------- | ----------- | ------- | ------------ | ------------------------------------- |
| image_ids | Required    | -       | Array        | An array of image IDs or image UUIDs. |

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type    | Description                                                  |
| ---------------- | ------------ | ------------------------------------------------------------ |
| id               | Integer      | The image ID.                                                |
| uuid             | String       | The image UUID.                                              |
| alias            | String       | The image alias.                                             |
| created_at       | String       | A timestamp that represents when the image was created.      |
| updated_at       | String       | A timestamp that represents when the image was last updated. |
| path             | String       | The full image path.                                         |
| is_default       | Integer Flag | A flag that determines whether or not the image is the default selected for its associated product variant. |
| is_default_email | Integer Flag | A flag that determines whether or not the image is the default selected in email notifications when this product variant is ordered. |

```php
function updateVariantImages(
    UpdateVariantImagesRequest $body,
    string $domain,
    string $v2Ext,
    string $productId,
    string $variantId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateVariantImagesRequest`](../../doc/models/update-variant-images-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `productId` | `string` | Template, Required | - |
| `variantId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateVariantImages`](../../doc/models/update-variant-images.md).

## Example Usage

```php
$body = UpdateVariantImagesRequestBuilder::init(
    [
        1,
        2,
        3,
        '43d3daf7-c069-40e8-9ab1-886b0a9a2a08'
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$productId = 'product_id4';

$variantId = 'variant_id4';

$imagesController = $client->getImagesController();
$apiResponse = $imagesController->updateVariantImages(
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
    echo 'UpdateVariantImages:';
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
      "id": 5,
      "uuid": "73c17b54-72dc-493d-b3e0-5655cea1c1ce",
      "alias": "google-logo5",
      "created_at": "2021-09-13T14:26:34.000000Z",
      "updated_at": "2021-09-13T14:26:34.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-5/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    },
    {
      "id": 4,
      "uuid": "470d196e-b9ff-46e0-bb85-c707621c66d0",
      "alias": "google-logo4",
      "created_at": "2021-09-13T14:26:27.000000Z",
      "updated_at": "2021-09-13T14:26:27.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-4/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0
    }
  ]
}
```

