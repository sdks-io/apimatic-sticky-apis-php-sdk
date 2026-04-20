# Misc

```php
$miscController = $client->getMiscController();
```

## Class Name

`MiscController`


# Validate Address

```php
function validateAddress(ValidateAddressRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ValidateAddressRequest`](../../doc/models/validate-address-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = ValidateAddressRequestBuilder::init(
    234,
    'John',
    'Doe',
    'Rua Padre Antonio D\'Angelo 121',
    'Casa Verde',
    'Sao Paulo',
    'SP',
    '02516',
    30
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$miscController = $client->getMiscController();
$apiResponse = $miscController->validateAddress(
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

