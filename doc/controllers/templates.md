# Templates

```php
$templatesController = $client->getTemplatesController();
```

## Class Name

`TemplatesController`

## Methods

* [GET Cancellation Note Templates](../../doc/controllers/templates.md#get-cancellation-note-templates)
* [GET Default Note Templates](../../doc/controllers/templates.md#get-default-note-templates)
* [GET Refund Note Templates](../../doc/controllers/templates.md#get-refund-note-templates)
* [GET Restart Reset Subscription Note Templates](../../doc/controllers/templates.md#get-restart-reset-subscription-note-templates)
* [GET Subscription Credit Note Templates](../../doc/controllers/templates.md#get-subscription-credit-note-templates)


# GET Cancellation Note Templates

A method to GET available Cancellation Type Note Templates.

**Response Data**\
Response parameters expected in each Cancellation Type Note Templates object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                             | Integer       | The Cancellation Type Note Template ID.                          |
| name                             | String       | The Cancellation Type Note Template name.                          |
| is_global                             | Boolean       | True if the Cancellation Type Note Template is global.                          |
| is_editable                             | Boolean       | True if the Cancellation Type Note Template can be edited.                          |
| campaigns                             | Array       | The associated campaigns with the Cancellation Type Note Template.                          |
| content                             | String       | The Cancellation Type Note Template content.                          |

```php
function getCancellationNoteTemplates(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetCancellationNoteTemplates`](../../doc/models/get-cancellation-note-templates.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$templatesController = $client->getTemplatesController();
$apiResponse = $templatesController->getCancellationNoteTemplates(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetCancellationNoteTemplates:';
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
      "name": "Defective",
      "is_global": 1,
      "is_editable": 1,
      "campaigns": [],
      "content": "Defective product"
    },
    {
      "id": 4,
      "name": "No money",
      "is_global": 1,
      "is_editable": 0,
      "campaigns": [],
      "content": "Customer does not have money"
    },
    {
      "id": 7,
      "name": "Jeff CBD Note Test",
      "is_global": 1,
      "is_editable": 1,
      "campaigns": [],
      "content": "Please make note here."
    },
    {
      "id": 8,
      "name": "Test Test",
      "is_global": 1,
      "is_editable": 1,
      "campaigns": [],
      "content": "Make notes here."
    },
    {
      "id": 9,
      "name": "Test 3",
      "is_global": 1,
      "is_editable": 1,
      "campaigns": [],
      "content": "Notes here."
    },
    {
      "id": 11,
      "name": "Cancellation Reason 1",
      "is_global": 1,
      "is_editable": 0,
      "campaigns": [],
      "content": "Customer cancelled because Cancellation Reason 1"
    }
  ],
  "first_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/cancellation?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/cancellation?page=1",
  "next_page_url": null,
  "path": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/cancellation",
  "per_page": 100,
  "prev_page_url": null,
  "to": 6,
  "total": 6
}
```


# GET Default Note Templates

A method to GET available Default Type Note Templates.

**Response Data**\
Response parameters expected in each Default Type Note Templates object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                             | Integer       | The Default Type Note Template ID.                          |
| name                             | String       | The Default Type Note Template name.                          |
| is_global                             | Boolean       | True if the Default Type Note Template is global.                          |
| is_editable                             | Boolean       | True if the Default Type Note Template can be edited.                          |
| campaigns                             | Array       | The associated campaigns with the Default Type Note Template.                          |
| content                             | String       | The Default Type Note Template content.                          |

```php
function getDefaultNoteTemplates(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetDefaultNoteTemplates`](../../doc/models/get-default-note-templates.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$templatesController = $client->getTemplatesController();
$apiResponse = $templatesController->getDefaultNoteTemplates(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetDefaultNoteTemplates:';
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
      "name": "Notes",
      "is_global": 1,
      "is_editable": 1,
      "campaigns": [],
      "content": "Heres a note"
    },
    {
      "id": 6,
      "name": "Call Disp.",
      "is_global": 1,
      "is_editable": 0,
      "campaigns": [],
      "content": "add product request"
    }
  ],
  "first_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/default?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/default?page=1",
  "next_page_url": null,
  "path": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/default",
  "per_page": 100,
  "prev_page_url": null,
  "to": 2,
  "total": 2
}
```


# GET Refund Note Templates

A method to GET available Refund Type Note Templates.

**Response Data**\
Response parameters expected in each Refund Type Note Templates object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                             | Integer       | The Refund Type Note Template ID.                          |
| name                             | String       | The Refund Type Note Template name.                          |
| is_global                             | Boolean       | True if the Refund Type Note Template is global.                          |
| is_editable                             | Boolean       | True if the Refund Type Note Template can be edited.                          |
| campaigns                             | Array       | The associated campaigns with the Refund Type Note Template.                          |
| content                             | String       | The Refund Type Note Template content.                          |

```php
function getRefundNoteTemplates(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetRefundNoteTemplates`](../../doc/models/get-refund-note-templates.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$templatesController = $client->getTemplatesController();
$apiResponse = $templatesController->getRefundNoteTemplates(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetRefundNoteTemplates:';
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
      "name": "Damaged product",
      "is_global": 1,
      "is_editable": 0,
      "campaigns": [],
      "content": "Damaged product"
    },
    {
      "id": 5,
      "name": "I have too many",
      "is_global": 1,
      "is_editable": 1,
      "campaigns": [],
      "content": "Customer has too many of the items at their house."
    },
    {
      "id": 10,
      "name": "test note - EH",
      "is_global": 0,
      "is_editable": 1,
      "campaigns": [
        158
      ],
      "content": "customer does not want product going forward"
    },
    {
      "id": 12,
      "name": "Mitigate CBs",
      "is_global": 1,
      "is_editable": 0,
      "campaigns": [],
      "content": "Aventus test"
    }
  ],
  "first_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/refund?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/refund?page=1",
  "next_page_url": null,
  "path": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/refund",
  "per_page": 100,
  "prev_page_url": null,
  "to": 4,
  "total": 4
}
```


# GET Restart Reset Subscription Note Templates

A method to GET available Restart / Reset Subscription Type Note Templates

```php
function getRestartResetSubscriptionNoteTemplates(string $domain, string $v2Ext): ApiResponse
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

$templatesController = $client->getTemplatesController();
$apiResponse = $templatesController->getRestartResetSubscriptionNoteTemplates(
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


# GET Subscription Credit Note Templates

A method to GET available Subscription Credit Type Note Templates.

**Response Data**\
Response parameters expected in each Subscription Credit Type Note Templates object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                             | Integer       | The Subscription Credit Type Note Template ID.                          |
| name                             | String       | The Subscription Credit Type Note Template name.                          |
| is_global                             | Boolean       | True if the Subscription Credit Type Note Template is global.                          |
| is_editable                             | Boolean       | True if the Subscription Credit Type Note Template can be edited.                          |
| campaigns                             | Array       | The associated campaigns with the Subscription Credit Type Note Template.                          |
| content                             | String       | The Subscription Credit Type Note Template content.                          |

```php
function getSubscriptionCreditNoteTemplates(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetSubscriptionCreditNoteTemplates`](../../doc/models/get-subscription-credit-note-templates.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$templatesController = $client->getTemplatesController();
$apiResponse = $templatesController->getSubscriptionCreditNoteTemplates(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetSubscriptionCreditNoteTemplates:';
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
      "id": 13,
      "name": "fddfd",
      "is_global": 1,
      "is_editable": 0,
      "campaigns": [],
      "content": "fdfdf"
    }
  ],
  "first_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/subscription_credit?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/subscription_credit?page=1",
  "next_page_url": null,
  "path": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/subscription_credit",
  "per_page": 100,
  "prev_page_url": null,
  "to": 1,
  "total": 1
}
```

