# Tokenization

```php
$tokenizationController = $client->getTokenizationController();
```

## Class Name

`TokenizationController`

## Methods

* [Tokenize Payment](../../doc/controllers/tokenization.md#tokenize-payment)
* [Tokenize API Credentials](../../doc/controllers/tokenization.md#tokenize-api-credentials)


# Tokenize Payment

Get a temporary token that will be used as an alternative to sending personal cardholder information (card number, expiry, CVV) with a new_order call. It is passed to new_order via the `payment_token` attribute. The token is valid for 15 minutes

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| card_number | Required | \- | String | The card number 12-19 digits |
| cvv | Optional | \- | String | The cvv 3-4 digits |
| expiry | Required | \- | String | The expiry format is: MM-YYYY |
| brand | Optionally | Mapped by the cc number to (Visa, Master, AMEX, Discover, Diners) | String | The brand name |

```php
function tokenizePayment(TokenizePaymentRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`TokenizePaymentRequest`](../../doc/models/tokenize-payment-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TokenizePayment`](../../doc/models/tokenize-payment.md).

## Example Usage

```php
$body = TokenizePaymentRequestBuilder::init(
    '1312332123424212',
    '123',
    '10-2020',
    'visa'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$tokenizationController = $client->getTokenizationController();
$apiResponse = $tokenizationController->tokenizePayment(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TokenizePayment:';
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
    "token": "4ac679e4-f955-11e8-a7e3-12f0b4779fbe",
    "expires_at": "2018-12-06 08:03:55"
  }
}
```


# Tokenize API Credentials

This call is intended to be used to tokenize API credentials for each API endpoint.
The token in the response from this call can be used as the replacement of your plain API credentials (username and password), this is an alternative to keep your API credentials secure when making API calls.

##How to use the token
The token should be pass as a `Bearer` token in the `Authorization` header for the API call passed when creating the token. For example:

A call to `/api/v2/token/tokenize_payment ` will create a token specifically for the `tokenize_payment` endpoint, that token should be passed as a `Bearer` token in the `Authorization` header for the subsequent call to `/api/v2/tokenize_payment`.

##Important Note
The life of the token is 10 minutes from the time of its creation.

```php
function tokenizeApiCredentials(string $domain, string $v2Ext, string $method): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `method` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`TokenizeApiCredentials`](../../doc/models/tokenize-api-credentials.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$method = 'method6';

$tokenizationController = $client->getTokenizationController();
$apiResponse = $tokenizationController->tokenizeApiCredentials(
    $domain,
    $v2Ext,
    $method
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'TokenizeApiCredentials:';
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
    "token": "3365a176-fed9-11e8-a7e3-12f0b4779fbe"
  }
}
```

