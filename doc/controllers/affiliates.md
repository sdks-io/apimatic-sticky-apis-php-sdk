# Affiliates

Manage affiliate records and associate them to platform users.  Users can be whitelisted or blacklisted to one or more affiliates.

**Affiliate Access Types**\
These type IDs can be used when creating affiliate user permissions:

| ID  | Name      | Description                                                                                            |
| --- | --------- | ------------------------------------------------------------------------------------------------------ |
| 1   | whitelist | Users associated with affiliate permissions of this type can access orders with related affiliates.    |
| 2   | blacklist | Users associated with affiliate permissions of this type cannot access orders with related affiliates. |

```php
$affiliatesController = $client->getAffiliatesController();
```

## Class Name

`AffiliatesController`

## Methods

* [Get Affiliate Types](../../doc/controllers/affiliates.md#get-affiliate-types)
* [Get Affiliates](../../doc/controllers/affiliates.md#get-affiliates)
* [Get One Affiliate](../../doc/controllers/affiliates.md#get-one-affiliate)
* [Create Affiliate](../../doc/controllers/affiliates.md#create-affiliate)
* [Update Affiliate](../../doc/controllers/affiliates.md#update-affiliate)
* [Delete Affiliate](../../doc/controllers/affiliates.md#delete-affiliate)


# Get Affiliate Types

Fetch a list of affiliate type objects.

**Response Data**\
Response parameters expected in each affiliate type object contained within the `data` field **array**:

| Field  | Data Type    | Description                       |
| ------ | ------------ | --------------------------------- |
| id     | Integer      | The affiliate type ID.            |
| active | Integer Flag | The affiliate type active status. |
| name   | String       | The affiliate type full name.     |

```php
function getAffiliateTypes(string $domain, string $v2Ext): ApiResponse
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

$affiliatesController = $client->getAffiliatesController();
$apiResponse = $affiliatesController->getAffiliateTypes(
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


# Get Affiliates

Fetch a list of affiliates.

**Response Data**\
Response parameters expected in each affiliate object contained within the `data` field **array**:

| Field                                      | Data Type    | Description                                       |
| ------------------------------------------ | ------------ | ------------------------------------------------- |
| id                          | Integer      | The affiliate ID.                                                |
| type_id                     | Integer      | The affiliate type ID (See type table above for specification). |
| value                       | String       | The affiliate name (filter value).                               |
| network                     | String       | The affiliate network name.                                      |
| created_by                  | Integer      | The user ID that created the affiliate.                          |
| updated_by                  | Integer      | The user ID that last updated the affiliate.                     |
| created_at                  | String       | A timestamp that represents when the affiliate was created.      |
| updated_at                  | String       | A timestamp that represents when the affiliate was last updated. |
| type                        | Object       | An object representing the affiliate type.                       |
| type.id                     | Integer      | The affiliate type ID.                                           |
| type.name                   | String       | The affiliate type name.                                         |
| type.active                 | Integer Flag | The affiliate type active status.                                |

```php
function getAffiliates(string $domain, string $v2Ext): ApiResponse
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

$affiliatesController = $client->getAffiliatesController();
$apiResponse = $affiliatesController->getAffiliates(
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


# Get One Affiliate

Fetch a specific affiliate object by ID.

**Response Data**\
Response parameters expected in each affiliate object contained within the `data` field **array**:

| Field                              | Data Type    | Description                                                                 |
| ---------------------------------- | ------------ | --------------------------------------------------------------------------- |
| id                                 | Integer      | The affiliate ID.                                                           |
| type_id                            | Integer      | The affiliate type ID (See type table above).                               |
| value                              | String       | The affiliate name (filter value).                                          |
| network                            | String       | The affiliate network name.                                                 |
| created_by                         | Integer      | The user ID that created the affiliate.                                     |
| updated_by                         | Integer      | The user ID that last updated the affiliate.                                |
| created_at                         | String       | A timestamp that represents when the affiliate was created.                 |
| updated_at                         | String       | A timestamp that represents when the affiliate was last updated.            |
| type                               | Object       | An object representing the affiliate type.                                  |
| type.id                            | Integer      | The affiliate type ID.                                                      |
| type.name                          | String       | The affiliate type name.                                                    |
| type.active                        | Integer Flag | The affiliate type active status.                                           |
| users                              | Array        | An array of user objects.                                                   |
| users.\*.department_id             | Integer      | The user's department ID.                                                   |
| users.\*.timezone                  | String       | The user's timezone.                                                        |
| users.\*.id                        | Integer      | The user ID.                                                                |
| users.\*.is_active                 | Integer Flag | The user active status.                                                     |
| users.\*.name                      | String       | The user full name.                                                         |
| users.\*.email                     | String       | The user email address.                                                     |
| permissions                        | Array        | An array of affiliate permission objects.                                   |
| permissions.\*.id                  | Integer      | The affiliate permission ID.                                                |
| permissions.\*.user_id             | Integer      | The trial workflow unit ID.                                                 |
| permissions.\*.affiliate_id        | Integer      | The affiliate ID associated with the permission.                            |
| permissions.\*.access_type_id      | Integer      | The access type (See type table above for specification).                   |
| permissions.\*.access_type_verbose | String       | The access type name in all caps.                                           |
| permissions.\*.created_by          | Integer      | The user ID that created the affiliate permission.                          |
| permissions.\*.updated_by          | Integer      | The user ID that last updated the affiliate permission.                     |
| permissions.\*.created_at          | String       | A timestamp that represents when the affiliate permission was created.      |
| permissions.\*.updated_at          | String       | A timestamp that represents when the affiliate permission was last updated. |

```php
function getOneAffiliate(string $domain, string $v2Ext): ApiResponse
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

$affiliatesController = $client->getAffiliatesController();
$apiResponse = $affiliatesController->getOneAffiliate(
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


# Create Affiliate

Create a new affiliate.

**Request Data**\
Request parameters expected during this API call:

| Field    | Requirement | Default | Data Type | Description                                                     |
| -------- | ----------- | ------- | --------- | --------------------------------------------------------------- |
| type_id  | Required    | -       | Integer   | The affiliate type ID (See type table above for specification). |
| value    | Required    | -       | String    | The affiliate name (filter value).                              |
| network  | Optional    |        | String    | The affiliate network name.                                     |

```php
function createAffiliate(CreateAffiliateRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateAffiliateRequest`](../../doc/models/create-affiliate-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = CreateAffiliateRequestBuilder::init(
    3,
    'Red Crane Marketing LLC',
    'www.redcranemarketing.example.com'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$affiliatesController = $client->getAffiliatesController();
$apiResponse = $affiliatesController->createAffiliate(
    $body,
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


# Update Affiliate

Update an existing affiliate.

**Request Data**\
Request parameters expected during this API call:

| Field    | Requirement | Default | Data Type | Description                                                     |
| -------- | ----------- | ------- | --------- | --------------------------------------------------------------- |
| type_id  | Optional    | -       | Integer   | The affiliate type ID (See type table above for specification). |
| value    | Optional    | -       | String    | The affiliate name (filter value).                              |
| network  | Optional    | -       | String    | The affiliate network name.                                     |

```php
function updateAffiliate(UpdateAffiliateRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateAffiliateRequest`](../../doc/models/update-affiliate-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateAffiliateRequestBuilder::init(
    1,
    'VortexAffiliated NYC',
    'www.affiliaty-updated.com'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$affiliatesController = $client->getAffiliatesController();
$apiResponse = $affiliatesController->updateAffiliate(
    $body,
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


# Delete Affiliate

Delete an existing affiliate.

```php
function deleteAffiliate(string $domain, string $v2Ext): ApiResponse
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

$affiliatesController = $client->getAffiliatesController();
$apiResponse = $affiliatesController->deleteAffiliate(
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

