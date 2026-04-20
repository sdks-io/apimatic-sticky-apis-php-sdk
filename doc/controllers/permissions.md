# Permissions

Associate platform users to affiliate permissions.  Users can have `grant` or `revoke` access to affiliates.  These permissions will be leveraged on several analytics dashboards.

```php
$permissionsController = $client->getPermissionsController();
```

## Class Name

`PermissionsController`

## Methods

* [Get User Affiliate Permissions](../../doc/controllers/permissions.md#get-user-affiliate-permissions)
* [Get User Granted Affiliate Permissions](../../doc/controllers/permissions.md#get-user-granted-affiliate-permissions)
* [Get User Revoked Affiliate Permissions](../../doc/controllers/permissions.md#get-user-revoked-affiliate-permissions)
* [Grant User Affiliate Permissions](../../doc/controllers/permissions.md#grant-user-affiliate-permissions)
* [Revoke User Affiliate Permissions](../../doc/controllers/permissions.md#revoke-user-affiliate-permissions)
* [Clear User Affiliate Permissions](../../doc/controllers/permissions.md#clear-user-affiliate-permissions)


# Get User Affiliate Permissions

Fetch a list of all affiliate permission objects associated with a platform user.

**Response Data**\
Response parameters expected in each affiliate permission object contained within the `data` field **array**:

| Field               | Data Type    | Description                                                                 |
| ------------------- | ------------ | --------------------------------------------------------------------------- |
| id                  | Integer      | The affiliate permission ID.                                                |
| user_id             | Integer      | The user associated with the affiliate permission ID.                       |
| affiliate_id        | Integer      | The affiliate ID associated with the permission.                            |
| access_type_id      | Integer      | The access type (See type table above for specification).                   |
| access_type_verbose | String       | The access type name in all caps.                                           |
| created_by          | Integer      | The user ID that created the affiliate permission.                          |
| updated_by          | Integer      | The user ID that last updated the affiliate permission.                     |
| created_at          | String       | A timestamp that represents when the affiliate permission was created.      |
| updated_at          | String       | A timestamp that represents when the affiliate permission was last updated. |
| user                | Object       | An object representing the user.                                            |
| user.department_id  | Integer      | The user's department ID.                                                   |
| user.timezone       | String       | The user's timezone.                                                        |
| user.id             | Integer      | The user ID.                                                                |
| user.is_active      | Integer Flag | The user active status.                                                     |
| user.name           | String       | The user full name.                                                         |
| user.email          | String       | The user email address.                                                     |

```php
function getUserAffiliatePermissions(string $domain, string $v2Ext): ApiResponse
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

$permissionsController = $client->getPermissionsController();
$apiResponse = $permissionsController->getUserAffiliatePermissions(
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


# Get User Granted Affiliate Permissions

Fetch a list of `whitelist` type affiliate permission objects associated with a platform user.

**Response Data**\
Response parameters expected in each affiliate permission object contained within the `data` field **array**:

| Field               | Data Type    | Description                                                                 |
| ------------------- | ------------ | --------------------------------------------------------------------------- |
| id                  | Integer      | The affiliate permission ID.                                                |
| user_id             | Integer      | The user associated with the affiliate permission ID.                       |
| affiliate_id        | Integer      | The affiliate ID associated with the permission.                            |
| access_type_id      | Integer      | The access type (See type table above for specification).                   |
| access_type_verbose | String       | The access type name in all caps.                                           |
| created_by          | Integer      | The user ID that created the affiliate permission.                          |
| updated_by          | Integer      | The user ID that last updated the affiliate permission.                     |
| created_at          | String       | A timestamp that represents when the affiliate permission was created.      |
| updated_at          | String       | A timestamp that represents when the affiliate permission was last updated. |
| user                | Object       | An object representing the user.                                            |
| user.department_id  | Integer      | The user's department ID.                                                   |
| user.timezone       | String       | The user's timezone.                                                        |
| user.id             | Integer      | The user ID.                                                                |
| user.is_active      | Integer Flag | The user active status.                                                     |
| user.name           | String       | The user full name.                                                         |
| user.email          | String       | The user email address.                                                     |

```php
function getUserGrantedAffiliatePermissions(string $domain, string $v2Ext): ApiResponse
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

$permissionsController = $client->getPermissionsController();
$apiResponse = $permissionsController->getUserGrantedAffiliatePermissions(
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


# Get User Revoked Affiliate Permissions

Fetch a list of `blacklist` type affiliate permission objects associated with a platform user.

**Response Data**\
Response parameters expected in each affiliate permission object contained within the `data` field **array**:

| Field               | Data Type    | Description                                                                 |
| ------------------- | ------------ | --------------------------------------------------------------------------- |
| id                  | Integer      | The affiliate permission ID.                                                |
| user_id             | Integer      | The user associated with the affiliate permission ID.                       |
| affiliate_id        | Integer      | The affiliate ID associated with the permission.                            |
| access_type_id      | Integer      | The access type (See type table above for specification).                   |
| access_type_verbose | String       | The access type name in all caps.                                           |
| created_by          | Integer      | The user ID that created the affiliate permission.                          |
| updated_by          | Integer      | The user ID that last updated the affiliate permission.                     |
| created_at          | String       | A timestamp that represents when the affiliate permission was created.      |
| updated_at          | String       | A timestamp that represents when the affiliate permission was last updated. |
| user                | Object       | An object representing the user.                                            |
| user.department_id  | Integer      | The user's department ID.                                                   |
| user.timezone       | String       | The user's timezone.                                                        |
| user.id             | Integer      | The user ID.                                                                |
| user.is_active      | Integer Flag | The user active status.                                                     |
| user.name           | String       | The user full name.                                                         |
| user.email          | String       | The user email address.                                                     |

```php
function getUserRevokedAffiliatePermissions(string $domain, string $v2Ext): ApiResponse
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

$permissionsController = $client->getPermissionsController();
$apiResponse = $permissionsController->getUserRevokedAffiliatePermissions(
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


# Grant User Affiliate Permissions

Associate `whitelist` type affiliate permissions to a platform user.

**Request Data**\
Request parameters expected during this API call:

| Field            | Requirement | Default | Data Type | Description                                                    |
| ---------------- | ----------- | ------- | --------- | -------------------------------------------------------------- |
| affiliates       | Required    | -       | Array     | Array of objects containing affiliate IDs.                     |
| affiliates.\*.id | Required    | -       | Integer   | The affiliate ID that will be associated to the platform user. |

```php
function grantUserAffiliatePermissions(
    GrantUserAffiliatePermissionsRequest $body,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`GrantUserAffiliatePermissionsRequest`](../../doc/models/grant-user-affiliate-permissions-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = GrantUserAffiliatePermissionsRequestBuilder::init(
    [
        AffiliateBuilder::init(
            1
        )->build(),
        AffiliateBuilder::init(
            2
        )->build(),
        AffiliateBuilder::init(
            3
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$permissionsController = $client->getPermissionsController();
$apiResponse = $permissionsController->grantUserAffiliatePermissions(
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


# Revoke User Affiliate Permissions

Associate `blacklist` type affiliate permissions to a platform user.

**Request Data**\
Request parameters expected during this API call:

| Field            | Requirement | Default | Data Type | Description                                                    |
| ---------------- | ----------- | ------- | --------- | -------------------------------------------------------------- |
| affiliates       | Required    | -       | Array     | Array of objects containing affiliate IDs.                     |
| affiliates.\*.id | Required    | -       | Integer   | The affiliate ID that will be associated to the platform user. |

```php
function revokeUserAffiliatePermissions(
    RevokeUserAffiliatePermissionsRequest $body,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RevokeUserAffiliatePermissionsRequest`](../../doc/models/revoke-user-affiliate-permissions-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = RevokeUserAffiliatePermissionsRequestBuilder::init(
    [
        AffiliateBuilder::init(
            4
        )->build(),
        AffiliateBuilder::init(
            5
        )->build(),
        AffiliateBuilder::init(
            6
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$permissionsController = $client->getPermissionsController();
$apiResponse = $permissionsController->revokeUserAffiliatePermissions(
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


# Clear User Affiliate Permissions

Completely remove affiliate permissions from a platform user.

```php
function clearUserAffiliatePermissions(string $domain, string $v2Ext): ApiResponse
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

$permissionsController = $client->getPermissionsController();
$apiResponse = $permissionsController->clearUserAffiliatePermissions(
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

