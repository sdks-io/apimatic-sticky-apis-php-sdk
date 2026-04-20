# Communications

```php
$communicationsController = $client->getCommunicationsController();
```

## Class Name

`CommunicationsController`

## Methods

* [Enable SMS Communication](../../doc/controllers/communications.md#enable-sms-communication)
* [Disable SMS Communication](../../doc/controllers/communications.md#disable-sms-communication)


# Enable SMS Communication

Enable SMS communications by the contact ID

```php
function enableSmsCommunication(string $domain, string $v2Ext, string $contactId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$communicationsController = $client->getCommunicationsController();
$apiResponse = $communicationsController->enableSmsCommunication(
    $domain,
    $v2Ext,
    $contactId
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


# Disable SMS Communication

Disable SMS communications by the contact ID

```php
function disableSmsCommunication(string $domain, string $v2Ext, string $contactId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$communicationsController = $client->getCommunicationsController();
$apiResponse = $communicationsController->disableSmsCommunication(
    $domain,
    $v2Ext,
    $contactId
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

