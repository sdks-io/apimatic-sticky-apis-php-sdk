# Gateways

```php
$gatewaysController = $client->getGatewaysController();
```

## Class Name

`GatewaysController`

## Methods

* [Get Accounts](../../doc/controllers/gateways.md#get-accounts)
* [Get Account Fields](../../doc/controllers/gateways.md#get-account-fields)
* [Get Profiles](../../doc/controllers/gateways.md#get-profiles)
* [Get Profile Details](../../doc/controllers/gateways.md#get-profile-details)
* [Add Profile](../../doc/controllers/gateways.md#add-profile)
* [Update Profile](../../doc/controllers/gateways.md#update-profile)


# Get Accounts

Fetch all the payments providers.

**Response Data**\
Response parameters expected in the object contained within the `data` field **array**:

| Field                              | Data Type    | Description                                                                 |
| ---------------------------------- | ------------ | --------------------------------------------------------------------------- |
| id                                 | Integer      | The payment provider id.                                                           |
| name                            | String      | The payment provider uuid.                               |
| type                              | String       | The payment provider type (credit card/alternative)                                         |                              |

```php
function getAccounts(string $domain, string $v2Ext): ApiResponse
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

$gatewaysController = $client->getGatewaysController();
$apiResponse = $gatewaysController->getAccounts(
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


# Get Account Fields

Fetch all the fields for the given payment gateway.

**Response Data**\
Response parameters expected in the object contained within the `data` field **array**:

| Field                              | Data Type    | Description                                                                 |
| ---------------------------------- | ------------ | --------------------------------------------------------------------------- |
| global_fields                                 | Object      | Contains all the global fields (one **Object** per field) for the given payment account.                                                           |
| account_fields                            | Object      | Contains all the account fields (one **Object** per field) for the given payment account.                                |
| fee_fields                              | Object       | Contains all the fee fields (one **Object** per field) for the given payment account.                                           |                              |
| provider_custom_fields                         | Object or null       | Contains all the custom fields (one **Object** per field) for the given payment account provider.                 |

```php
function getAccountFields(string $domain, string $v2Ext, string $gatewayAccountId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `gatewayAccountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$gatewayAccountId = 'gateway_account_id4';

$gatewaysController = $client->getGatewaysController();
$apiResponse = $gatewaysController->getAccountFields(
    $domain,
    $v2Ext,
    $gatewayAccountId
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


# Get Profiles

Fetch a list of Profile objects for the given account ID.

**Response Data**\
Response parameters expected in each Provider object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| account_id                               | Integer      | The account ID.                       |
| id                             | Integer       | The Profile ID.                     |
| alias                        | String | The Profile alias.            |
| account_name                       | String | The account alias.           |
| currency                       | Object      | The Profile currency details. |
| currency.title                       | String      | The Profile currency long name. |
| currency.code                       | String       | The Profile currency code. |
| currency.symbol_left                       | String       | The Profile currency symbol. |
| currency.id                            | String        | The Profile currency ID. |

```php
function getProfiles(string $domain, string $v2Ext, string $gatewayAccountId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `gatewayAccountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$gatewayAccountId = 'gateway_account_id4';

$gatewaysController = $client->getGatewaysController();
$apiResponse = $gatewaysController->getProfiles(
    $domain,
    $v2Ext,
    $gatewayAccountId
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


# Get Profile Details

Fetch a Profile object by ID.

**Response Data**\
Response parameters expected in the Profile object contained within the data field **object**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| account_id                               | Integer      | The account ID.                       |
| id                             | Integer       | The Profile ID.                     |
| alias                        | String | The Profile alias.            |
| account_name                       | String | The account alias.           |
| currency                       | Object      | The Profile currency details. |
| currency.title                       | String      | The Profile currency long name. |
| currency.code                       | String       | The Profile currency code. |
| currency.symbol_left                       | String       | The Profile currency symbol. |
| currency.id                            | String        | The Profile currency ID. |
| fields                            | Object        | The Profile fields. |
| fields.global_fields                             | Object        | Object of global fields associated with the Profile. |
| fields.global_fields.cancellation_url              | String      | The fallback url after a cancellation has been made. |
| fields.global_fields.chargeback_fee                     | Numeric       | The Profile chargeback fee. |
| fields.global_fields.customer_service_email                 | String      | The Profile customer service email. |
| fields.global_fields.customer_service_email_from                    | String        | The Profile email from used when emails are sended. |
| fields.global_fields.customer_service_number               | String      | The Profile customer service number. |
| fields.global_fields.cvv             | Integer Flag | Specifies the Profile's type of CVV. |
| fields.global_fields.descriptor            | String | The Profile descriptor. |
| fields.global_fields.global_monthly_cap     | Numeric | The Profile maximum monthly amount. |
| fields.global_fields.merchant_id    | String | The Profile merchant id (can be an ID, UUID or string). |
| fields.global_fields.mid_group   |  String      | The profile group used for traffic balancing. |
| fields.global_fields.processor            | Integer Flag        | The Profile processor ID. |
| fields.global_fields.reserve_cap            | Numeric        | The Profile maximum amount of reserves. |
| fields.global_fields.reserve_percent        | Numeric        | The Profile reserves percentaje. |
| fields.global_fields.reserve_term           | Integer Flag        | The Profile reserves term id. |
| fields.global_fields.reserve_term_days      | Numeric        | The Profile reserves term days quantity. |
| fields.global_fields.transaction_fee        | Numeric        | The Profile transactions fee. |
| fields.global_fields.url           | String        | The Profile main landing page. |
| fields.global_fields.vertical          | Integer Flag        | The Profile vertical id. |
| fields.account_fields           | Object        | The Profile account fields. |
| fields.account_fields.api_login      | String        | The Profile user. |
| fields.account_fields.capture_on_shipment     | Integer Flag        | Indicate whether the Profile should capture on shipment or not. |
| fields.account_fields.lime_light_3d_verify    | Integer Flag        | Indicate whether the Profile should use 3d verification or not. |
| fields.account_fields.signature_key          | String        | The Profile signature key. |
| fields.account_fields.subscription_3d_protection            | Integer Flag        | The Profile 3D protection type. |
| fields.account_fields.test_mode            | Boolean        | Indicate whether the Profile should run on test mode or not. |
| fields.account_fields.trans_key           | String       | The Profile trans key. |
| fields.account_fields.use_pre_auth_filter         | Boolean       | Indicate whether the the Profile should check for available balance before making a purchase. |
| fields.account_fields.void_pre_auth           | Boolean       | Void for pre_auth. |
| fields.fee_fields            | Object       | The Profile fees options. |
| fields.fee_fields.monthly_fee        | Numeric       | The Profile monthly fee. |
| fields.fee_fields.batch_fee          | Numeric       | The Profile fees for batch operations. |
| fields.fee_fields.visa          | Numeric       | The Profile fees for Visa payments. |
| fields.fee_fields.mastercard     | Numeric       | The Profile fees for Mastercard payments. |
| fields.fee_fields.discover       | Numeric       | The Profile fees for Discover payments. |
| fields.fee_fields.american_express            | Numeric       | The Profile fees for American Express payments. |
| fields.fee_fields.other            | Numeric       | The Profile fees for other payments types. |
| fields.fee_fields.refund_processing_fee            | Numeric       | The Profile fees for refundings. |
| fields.fee_fields.currency           | String Flag       | The Profile currency (default USD). |

```php
function getProfileDetails(string $domain, string $v2Ext, string $gatewayProfileId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `gatewayProfileId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$gatewayProfileId = 'gateway_profile_id4';

$gatewaysController = $client->getGatewaysController();
$apiResponse = $gatewaysController->getProfileDetails(
    $domain,
    $v2Ext,
    $gatewayProfileId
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


# Add Profile

Create a profile for the given payment provider. The correct payment provider ID for the URI can be found using the Get Accounts endpoint.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| alias | Required | \- | String(255) | The Profile alias. |
| fields | Required | \- | Object | Object containing the global_fields, account_fields, and fee_fields for the Profile. |
| currency | Optional | 1 | String Flag | The Profile currency (default USD). |
| fields.global_fields | Required | \- | Object | Object of global fields associated with the Profile. |
| fields.global_fields.cancellation_url | Optional | `null` | String(255) | The fallback url after a cancellation has been made. |
| fields.global_fields.chargeback_fee | Optional | 0 | Numeric | The Profile chargeback fee. |
| fields.global_fields.customer_service_email | Optional | `null` | String(255) | The Profile customer service email. |
| fields.global_fields.customer_service_email_from | Optional | `null` | String(255) | The Profile email from used when emails are sended. |
| fields.global_fields.customer_service_number | Required | \- | String(30) | The Profile customer service number. |
| fields.global_fields.cvv | Optional | `null` | Integer Flag | Specifies the Profile's type of CVV. |
| fields.global_fields.descriptor | Required | \- | String(255) | The Profile descriptor. |
| fields.global_fields.global_monthly_cap | Required | \- | Numeric | The Profile maximum monthly amount. |
| fields.global_fields.merchant_id | Required | \- | String(255) | The Profile merchant id (can be an ID, UUID or string). |
| fields.global_fields.mid_group | Optional | `null` | String | The profile group used for traffic balancing. |
| fields.global_fields.processor | Optional | `null` | Integer Flag | The Profile processor id. |
| fields.global_fields.reserve_cap | Optional | `null` | Numeric | The Profile maximum amount of reserves. |
| fields.global_fields.reserve_percent | Optional | `null` | Numeric | The Profile reserves percentaje. |
| fields.global_fields.reserve_term | Optional | `null` | Integer Flag | The Profile reserves term id. |
| fields.global_fields.reserve_term_days | Optional | `null` | Numeric | The Profile reserves term days quantity. |
| fields.global_fields.transaction_fee | Optional | `null` | Numeric | The Profile transactions fee. |
| fields.global_fields.url | Optional | `null` | String(255) | The Profile main landing page. |
| fields.global_fields.vertical | Optional | 0 | Integer Flag | The Profile vertical id. |
| fields.account_fields | Optional | `null` | Object | The Profile account fields. |
| fields.account_fields.api_login | Required | \- | String(255) | The Profile user. |
| fields.account_fields.capture_on_shipment | Required | \- | Integer Flag | Indicate whether the Profile should capture on shipment or not. |
| fields.account_fields.lime_light_3d_verify | Required | \- | Integer Flag | Indicate whether the Profile should use 3d verification or not. |
| fields.account_fields.signature_key | Required | \- | String(255) | The Profile signature key. |
| fields.account_fields.subscription_3d_protection | Required Sometimes | \- | Integer Flag | The Profile 3D protection type (required if `fields.account_fields.lime_light_3d_verify` is `true`). |
| fields.account_fields.test_mode | Required | \- | Boolean | Indicate whether the Profile should run on test mode or not. |
| fields.account_fields.trans_key | Required | \- | String(255) | The Profile trans key. |
| fields.account_fields.use_pre_auth_filter | Required | \- | Boolean | Indicate whether the the Profile should check for available balance before making a purchase. |
| fields.account_fields.void_pre_auth | Required Sometimes | \- | Boolean | Void for pre_auth (required if `fields.account_fields.use_pre_auth_filter` is `true`). |
| fields.fee_fields | Optional | \[\] | Object | The Profile fees options. |
| fields.fee_fields.monthly_fee | Optional | \- | Numeric | The Profile monthly fee. |
| fields.fee_fields.batch_fee | Optional | \- | Numeric | The Profile fees for batch operations. |
| fields.fee_fields.visa | Optional | 0 | Numeric | The Profile fees for Visa payments. |
| fields.fee_fields.mastercard | Optional | 0 | Numeric | The Profile fees for Mastercard payments. |
| fields.fee_fields.discover | Optional | 0 | Numeric | The Profile fees for Discover payments. |
| fields.fee_fields.american_express | Optional | 0 | Numeric | The Profile fees for American Express payments. |
| fields.fee_fields.other | Optional | 0 | Numeric | The Profile fees for other payments types. |
| fields.fee_fields.refund_processing_fee | Optional | 0 | Numeric | The Profile fees for refundings. |

**Response Data**  
The created Profile, response parameters expected in the object contained within the `data` field **object**:

| Field | Data Type | Description |
| --- | --- | --- |
| global_fields | Object | Contains all the global fields (one **Object** per field) for the given payment account. |
| account_fields | Object | Contains all the account fields (one **Object** per field) for the given payment account. |
| fee_fields | Object | Contains all the fee fields (one **Object** per field) for the given payment account. |
| provider_custom_fields | Object or null | Contains all the custom fields (one **Object** per field) for the given payment account provider. |

```php
function addProfile(
    AddProfileRequest $body,
    string $domain,
    string $v2Ext,
    string $gatewayProviderId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddProfileRequest`](../../doc/models/add-profile-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `gatewayProviderId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = AddProfileRequestBuilder::init(
    'Test capture api',
    1,
    FieldsBuilder::init(
        GlobalFieldsBuilder::init(
            'https://test.com/cancel',
            0,
            'test@foo.com',
            '',
            213113,
            65,
            'desc',
            50000000,
            'Merch123',
            60
        )->build(),
        AccountFieldsBuilder::init(
            '7FFC9EUIS787HKS008978721C68353ECC2306D79A2B74B7D9029FB7AC72687DA38BBDACA27F7D101508AE7CE2FB65A8C3325781403EC527',
            0,
            0,
            '12312dasdvVVV',
            1,
            1,
            '123123adNN',
            0
        )->build(),
        FeeFieldsBuilder::init(
            0,
            0,
            0,
            100,
            0,
            0,
            0
        )->build()
    )->build()
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$gatewayProviderId = 'gateway_provider_id6';

$gatewaysController = $client->getGatewaysController();
$apiResponse = $gatewaysController->addProfile(
    $body,
    $domain,
    $v2Ext,
    $gatewayProviderId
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


# Update Profile

Update the given Profile.

**Request Data**\
Request parameters expected during this API call:

| Field                             | Requirement | Default | Data Type    | Description                            |
| --------------------------------- | -------- | --- | ------------ | -------------------------------------- |
| alias                              | Optional | - | String(255)       | The Profile alias.                     |
| fields                         | Optional | - | Object | Object containing the global_fields, account_fields, and fee_fields for the Profile.            |
| fields.global_fields                             | Optional | - | Object        | Object of global fields associated with the Profile. |
| fields.global_fields.cancellation_url              | Optional | `null` | String(255)      | The fallback url after a cancellation has been made. |
| fields.global_fields.chargeback_fee                     | Optional | 0 | Numeric       | The Profile chargeback fee. |
| fields.global_fields.customer_service_email                 | Optional | `null`  | String(255)    | The Profile customer service email. |
| fields.global_fields.customer_service_email_from                    | Optional | `null` | String(255)        | The Profile email from used when emails are sended. |
| fields.global_fields.customer_service_number               | Optional | - | String(30)      | The Profile customer service number. |
| fields.global_fields.cvv             | Optional | `null` | Integer Flag | Specifies the Profile's type of CVV. |
| fields.global_fields.descriptor            | Optional | - | String(255) | The Profile descriptor. |
| fields.global_fields.global_monthly_cap     | Optional | - | Numeric | The Profile maximum monthly amount. |
| fields.global_fields.merchant_id    | Optional | - | String(255) | The Profile merchant id (can be an ID, UUID or string). |
| fields.global_fields.mid_group   | Optional | `null` | String      | The profile group used for traffic balancing. |
| fields.global_fields.processor           | Optional | `null` | Integer Flag        | The Profile processor id. |
| fields.global_fields.reserve_cap           | Optional | `null` | Numeric        | The Profile maximum amount of reserves. |
| fields.global_fields.reserve_percent           | Optional | `null` | Numeric        | The Profile reserves percentaje. |
| fields.global_fields.reserve_term           | Optional | `null` | Integer Flag        | The Profile reserves term id. |
| fields.global_fields.reserve_term_days           | Optional | `null` | Numeric        | The Profile reserves term days quantity. |
| fields.global_fields.transaction_fee           | Optional | `null` | Numeric        | The Profile transactions fee. |
| fields.global_fields.url           | Optional | `null` | String(255)        | The Profile main landing page. |
| fields.global_fields.vertical           | Optional | 0 | Integer Flag        | The Profile vertical id. |
| fields.account_fields           | Optional | `null` | Object        | The Profile account fields. |
| fields.account_fields.api_login           | Optional | - | String(255)        | The Profile user. |
| fields.account_fields.capture_on_shipment           | Optional | - | Integer Flag        | Indicate whether the Profile should capture on shipment or not. |
| fields.account_fields.lime_light_3d_verify           | Optional | - | Integer Flag        | Indicate whether the Profile should use 3d verification or not. |
| fields.account_fields.signature_key           | Optional | - | String(255)        | The Profile signature key. |
| fields.account_fields.subscription_3d_protection           | Required Sometimes | - | Integer Flag        | The Profile 3D protection type (required if `fields.account_fields.lime_light_3d_verify` is `true`). |
| fields.account_fields.test_mode           | Optional | - | Boolean        | Indicate whether the Profile should run on test mode or not. |
| fields.account_fields.trans_key           | Optional | - | String(255)       | The Profile trans key. |
| fields.account_fields.use_pre_auth_filter           | Optional | - | Boolean       | Indicate whether the the Profile should check for available balance before making a purchase. |
| fields.account_fields.void_pre_auth           | Required Sometimes | - | Boolean       | Void for pre_auth (required if `fields.account_fields.use_pre_auth_filter` is `true`). |
| fields.fee_fields           | Optional | [] | Object       | The Profile fees options. |
| fields.fee_fields.monthly_fee           | Optional | - | Numeric       | The Profile monthly fee. |
| fields.fee_fields.batch_fee           | Optional | - | Numeric       | The Profile fees for batch operations. |
| fields.fee_fields.visa           | Optional | 0 | Numeric       | The Profile fees for Visa payments. |
| fields.fee_fields.mastercard           | Optional | 0 | Numeric       | The Profile fees for Mastercard payments. |
| fields.fee_fields.discover           | Optional | 0 | Numeric       | The Profile fees for Discover payments. |
| fields.fee_fields.american_express           | Optional | 0 | Numeric       | The Profile fees for American Express payments. |
| fields.fee_fields.other           | Optional | 0 | Numeric       | The Profile fees for other payments types. |
| fields.fee_fields.refund_processing_fee           | Optional | 0 | Numeric       | The Profile fees for refundings. |

**Response Data**\
The updated Profile, response parameters expected in the object contained within the `data` field **object**:

| Field                              | Data Type    | Description                                                                 |
| ---------------------------------- | ------------ | --------------------------------------------------------------------------- |
| global_fields                                 | Object      | Contains all the global fields (one **Object** per field) for the given payment account.                                                           |
| account_fields                            | Object      | Contains all the account fields (one **Object** per field) for the given payment account.                                |
| fee_fields                              | Object       | Contains all the fee fields (one **Object** per field) for the given payment account.                                           |                              |
| provider_custom_fields                         | Object or null       | Contains all the custom fields (one **Object** per field) for the given payment account provider.                 |

```php
function updateProfile(UpdateProfileRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateProfileRequest`](../../doc/models/update-profile-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateProfileRequestBuilder::init(
    'Test capture api',
    1,
    FieldsUpdateProfileRequestBuilder::init(
        GlobalFieldsFieldsBuilder::init(
            50000000,
            213113,
            'desc',
            'Merch123'
        )->build(),
        AccountFieldsFieldsBuilder::init(
            '7FFC9EUIS787HKS008978721C68353ECC2306D79A2B74B7D9029FB7AC72687DA38BBDACA27F7D101508AE7CE2FB65A8C3325781403EC527',
            0,
            0,
            '12312dasdvVVV',
            1,
            1,
            '123123adNN'
        )->build(),
        FeeFieldsBuilder::init(
            0,
            0,
            0,
            100,
            0,
            0,
            0
        )->build()
    )->build()
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$gatewaysController = $client->getGatewaysController();
$apiResponse = $gatewaysController->updateProfile(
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

