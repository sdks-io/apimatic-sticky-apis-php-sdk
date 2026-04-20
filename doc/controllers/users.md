# Users

```php
$usersController = $client->getUsersController();
```

## Class Name

`UsersController`

## Methods

* [Get Users](../../doc/controllers/users.md#get-users)
* [Get Call Center Providers](../../doc/controllers/users.md#get-call-center-providers)
* [Get User Departments](../../doc/controllers/users.md#get-user-departments)


# Get Users

Fetch a list of user objects.

**Response Data**  
Response parameters expected in each user objects contained within the `data` field **array**:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The user ID. |
| name | String | The user first and last name. |
| email | String | The user's email. |
| timezone | String | The user's timezone. |
| is_active | Integer Flag | The user's active flag |
| call_center_provider_id | Integer | The user's call center provider ID that is determining wether the user is allowed to use SSO |
| created_at | String | A timestamp that represents when the user was created. |
| updated_at | String | A timestamp that represents when the user was last updated. |

```php
function getUsers(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetUsers`](../../doc/models/get-users.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$usersController = $client->getUsersController();
$apiResponse = $usersController->getUsers(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetUsers:';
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
      "department_id": 3,
      "timezone": "America/New_York",
      "id": 2,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "dtroshuk@sticky.io",
      "call_center_provider_id": 0
    },
    {
      "department_id": 0,
      "timezone": "America/New_York",
      "id": 999998,
      "is_active": 1,
      "name": "sticky.io API",
      "email": "admin@sticky.io",
      "call_center_provider_id": 0
    },
    {
      "department_id": 0,
      "timezone": "America/New_York",
      "id": 999999,
      "is_active": 1,
      "name": "sticky.io",
      "email": "admin@sticky.io",
      "call_center_provider_id": 0
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000002,
      "is_active": 1,
      "name": "n/a",
      "email": "",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000003,
      "is_active": 1,
      "name": "n/a",
      "email": "",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000004,
      "is_active": 1,
      "name": "BDP Agent",
      "email": "",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000005,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "troshuk@gmail.com",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000006,
      "is_active": 1,
      "name": "n/a",
      "email": "",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000007,
      "is_active": 1,
      "name": "n/a",
      "email": "",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000008,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000009,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "dtroshuk@sticky.io",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000010,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "dtroshuktest@gmail.com",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000013,
      "is_active": 1,
      "name": "n/a",
      "email": "",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000014,
      "is_active": 1,
      "name": "n/a",
      "email": "mmartin1@sticky.io",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000015,
      "is_active": 1,
      "name": "Matt Testing",
      "email": "mmartin@limelightcrm.com",
      "call_center_provider_id": 4
    },
    {
      "department_id": 19,
      "timezone": "America/New_York",
      "id": 1000016,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "dtroshuk@sticky.io",
      "call_center_provider_id": 4
    },
    {
      "department_id": 19,
      "timezone": "America/New_York",
      "id": 1000019,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "",
      "call_center_provider_id": 4
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000020,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "",
      "call_center_provider_id": 4
    }
  ],
  "first_page_url": "http://denys.dev2.sticky.io/dev/api/v2/users?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://denys.dev2.sticky.io/dev/api/v2/users?page=1",
  "next_page_url": null,
  "path": "http://denys.dev2.sticky.io/dev/api/v2/users",
  "per_page": 100,
  "prev_page_url": null,
  "to": 18,
  "total": 18
}
```


# Get Call Center Providers

Fetch a list of call center provider objects.

**Response Data**  
Response parameters expected in each call center provider objects contained within the `data` field **array**:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The call center provider's ID. |
| name | String | The call center provider's name. |

```php
function getCallCenterProviders(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetCallCenterProviders`](../../doc/models/get-call-center-providers.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$usersController = $client->getUsersController();
$apiResponse = $usersController->getCallCenterProviders(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetCallCenterProviders:';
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
      "id": 23,
      "name": "BDP Call Center"
    }
  ],
  "first_page_url": "http://denys.dev2.sticky.io/dev/api/v2/users/call_center_providers?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://denys.dev2.sticky.io/dev/api/v2/users/call_center_providers?page=1",
  "next_page_url": null,
  "path": "http://denys.dev2.sticky.io/dev/api/v2/users/call_center_providers",
  "per_page": 100,
  "prev_page_url": null,
  "to": 1,
  "total": 1
}
```


# Get User Departments

Fetch a list of department objects.

**Response Data**  
Response parameters expected in each department objects contained within the `data` field **array**:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The department's ID. |
| name | String | The department's name. |

```php
function getUserDepartments(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetUserDepartments`](../../doc/models/get-user-departments.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$usersController = $client->getUsersController();
$apiResponse = $usersController->getUserDepartments(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetUserDepartments:';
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
      "name": "Customer Service"
    },
    {
      "id": 2,
      "name": "Financial"
    },
    {
      "id": 3,
      "name": "Administrator"
    },
    {
      "id": 4,
      "name": "Technical"
    },
    {
      "id": 5,
      "name": "Fulfillment"
    },
    {
      "id": 17,
      "name": "Tier 1 Agent"
    },
    {
      "id": 18,
      "name": "Tier 2 Agent"
    },
    {
      "id": 19,
      "name": "Supervisor Agent"
    },
    {
      "id": 21,
      "name": "Manager"
    },
    {
      "id": 23,
      "name": "SalesForce Commerce Cloud"
    },
    {
      "id": 24,
      "name": "BigCommerce"
    },
    {
      "id": 25,
      "name": "Affiliate"
    },
    {
      "id": 26,
      "name": "Shopify"
    }
  ],
  "first_page_url": "http://denys.dev2.sticky.io/dev/api/v2/users/departments?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://denys.dev2.sticky.io/dev/api/v2/users/departments?page=1",
  "next_page_url": null,
  "path": "http://denys.dev2.sticky.io/dev/api/v2/users/departments",
  "per_page": 100,
  "prev_page_url": null,
  "to": 13,
  "total": 13
}
```

