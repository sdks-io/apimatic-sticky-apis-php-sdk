# Wallet

```php
$walletController = $client->getWalletController();
```

## Class Name

`WalletController`

## Methods

* [Create Contact Payment Source](../../doc/controllers/wallet.md#create-contact-payment-source)
* [Get Contact Payment Source](../../doc/controllers/wallet.md#get-contact-payment-source)
* [Update Contact Payment Source](../../doc/controllers/wallet.md#update-contact-payment-source)
* [Delete Contact Payment Source](../../doc/controllers/wallet.md#delete-contact-payment-source)
* [Get Contact Payment Sources](../../doc/controllers/wallet.md#get-contact-payment-sources)


# Create Contact Payment Source

Create a new payment source and attach it by customer ID

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| alias | Required | - | String | Desired name for the payment source.
| account_number | Required | - | Required | - | String | The account number depends of the payment type.
| payment_type_id | Required | - | Integer | An existed payment type ID.
| address_id | Required | - | Integer | An existed address ID.
| is_default | Optional | - | Integer Flag | Determines whether or not the payment source is set to be as default. Default is 1 for a first payment source and 0 for any additional one.
| expiry | Required Sometimes | - | StringInteger| The expiration date. Required if the payment type is CC. 4 digits. 2 for month 2 for years. 1224.

```php
function createContactPaymentSource(
    CreateContactPaymentSourceRequest $body,
    string $domain,
    string $v2Ext,
    string $contactId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateContactPaymentSourceRequest`](../../doc/models/create-contact-payment-source-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreateContactPaymentSource`](../../doc/models/create-contact-payment-source.md).

## Example Usage

```php
$body = CreateContactPaymentSourceRequestBuilder::init(
    'My entry',
    '4000094587032169',
    '1125',
    1,
    1,
    7
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$walletController = $client->getWalletController();
$apiResponse = $walletController->createContactPaymentSource(
    $body,
    $domain,
    $v2Ext,
    $contactId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CreateContactPaymentSource:';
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
    "is_default": 1,
    "alias": "My entry",
    "expiry": "1125",
    "first_6": "400009",
    "last_4": "2169",
    "updated_at": "2019-07-19 13:36:57",
    "created_at": "2019-07-19 13:36:57",
    "id": 41,
    "address": {
      "id": 7,
      "first_name": "Rodger",
      "last_name": "Heaney",
      "email": "wwright@limelightcrm.com",
      "phone": "619-319-0487",
      "phone_key": "6193190487",
      "street": "1917 Juston Garden Mount",
      "street_2": null,
      "city": "Eraport",
      "state": "OK",
      "zip": "10839-7197",
      "is_default": 0,
      "created_at": "2019-06-26 10:24:27",
      "updated_at": "2019-06-26 10:25:56",
      "deleted_at": null,
      "country": "US",
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Senior Developer",
        "email": "no-reply@limelightcrm.com",
        "call_center_provider_id": 0
      },
      "updator": null
    },
    "payment_type": {
      "id": 1,
      "name": "credit_card"
    },
    "payment_method": {
      "id": 78,
      "name": "visa",
      "description": "Visa",
      "is_cc_brand": 1
    },
    "creator": {
      "department_id": 3,
      "id": 2,
      "is_active": 1,
      "name": "Senior Developer",
      "email": "no-reply@limelightcrm.com",
      "call_center_provider_id": 0
    },
    "updator": null,
    "expiry_month": "11",
    "expiry_year": "25"
  }
}
```


# Get Contact Payment Source

Fetch a single payment source

**Response Data**\
Response parameters expected in payment method object contained within the `data` field **object**:

| Field | Data Type | Description
| - | - | - |
| alias | String | The payment source name.
| account_number | String | The account number.
| payment_type_id | Integer | The payment type ID.
| address_id | Integer | The address ID.
| is_default | Integer Flag | Determines whether or not the payment source is set to be as default.
| expiry | Integer| The expiration date. 2 for month 2 for years. 1224.

```php
function getContactPaymentSource(
    string $domain,
    string $v2Ext,
    string $contactId,
    string $paymentSourceId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |
| `paymentSourceId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$paymentSourceId = 'payment_source_id8';

$walletController = $client->getWalletController();
$apiResponse = $walletController->getContactPaymentSource(
    $domain,
    $v2Ext,
    $contactId,
    $paymentSourceId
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


# Update Contact Payment Source

Update an existing payment source that by the customer ID

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| alias | Optional | - | String | Desired name for the payment source.
| account_number | Optional | - | Required | - | String | The account number depends of the payment type.
| payment_type_id | Optional | - | Integer | An existed payment type ID.
| address_id | Optional | - | Integer | An existed address ID.
| is_default | Optional | - | Integer Flag | Determines whether or not the payment source is set to be as default. Default is 1 for a first payment source and 0 for any additional one.
| expiry | Required Sometimes | - | Integer| The expiration date. Required if the payment type is CC. 4 digits. 2 for month 2 for years. 1224.

```php
function updateContactPaymentSource(
    UpdateContactPaymentSourceRequest $body,
    string $domain,
    string $v2Ext,
    string $contactId,
    string $paymentSourceId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateContactPaymentSourceRequest`](../../doc/models/update-contact-payment-source-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |
| `paymentSourceId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateContactPaymentSourceRequestBuilder::init(
    '1125',
    0,
    2
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$paymentSourceId = 'payment_source_id8';

$walletController = $client->getWalletController();
$apiResponse = $walletController->updateContactPaymentSource(
    $body,
    $domain,
    $v2Ext,
    $contactId,
    $paymentSourceId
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


# Delete Contact Payment Source

Delete an existing payment source

```php
function deleteContactPaymentSource(
    string $domain,
    string $v2Ext,
    string $contactId,
    string $paymentSourceId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |
| `paymentSourceId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteContactPaymentSource`](../../doc/models/delete-contact-payment-source.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$paymentSourceId = 'payment_source_id8';

$walletController = $client->getWalletController();
$apiResponse = $walletController->deleteContactPaymentSource(
    $domain,
    $v2Ext,
    $contactId,
    $paymentSourceId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteContactPaymentSource:';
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


# Get Contact Payment Sources

Fetch a list of all payment sources by the customer ID

**Response Data**\
Response parameters expected in payment source object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| alias | String | The payment source name.
| account_number | String | The account number.
| payment_type_id | Integer | The payment type ID.
| address_id | Integer | The address ID.
| is_default | Integer Flag | Determines whether or not the payment source is set to be as default.
| expiry | Integer| The expiration date. 2 for month 2 for years. 1224.

```php
function getContactPaymentSources(string $domain, string $v2Ext, string $contactId): ApiResponse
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

$walletController = $client->getWalletController();
$apiResponse = $walletController->getContactPaymentSources(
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

