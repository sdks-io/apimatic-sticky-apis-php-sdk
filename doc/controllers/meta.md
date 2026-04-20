# Meta

Below you will find methods to retrieve different IDs that are required when creating or updating Billing Model(s)

```php
$metaController = $client->getMetaController();
```

## Class Name

`MetaController`

## Methods

* [Get Types](../../doc/controllers/meta.md#get-types)
* [Get Frequency Types](../../doc/controllers/meta.md#get-frequency-types)
* [Get Days](../../doc/controllers/meta.md#get-days)
* [Get Weeks](../../doc/controllers/meta.md#get-weeks)
* [Get Channels](../../doc/controllers/meta.md#get-channels)
* [Get Payment Methods](../../doc/controllers/meta.md#get-payment-methods)
* [Get Coupon Types](../../doc/controllers/meta.md#get-coupon-types)
* [Get Coupon Discount Types](../../doc/controllers/meta.md#get-coupon-discount-types)
* [Get Coupon Discount Behavior Types](../../doc/controllers/meta.md#get-coupon-discount-behavior-types)
* [Get Offer Types](../../doc/controllers/meta.md#get-offer-types)
* [Get Cycle Types](../../doc/controllers/meta.md#get-cycle-types)
* [Get Terminating Cycle Types](../../doc/controllers/meta.md#get-terminating-cycle-types)
* [Get Bundle Types](../../doc/controllers/meta.md#get-bundle-types)
* [Get Price Types](../../doc/controllers/meta.md#get-price-types)
* [Get Weight Types](../../doc/controllers/meta.md#get-weight-types)


# Get Types

Fetch a list of billing model types.

**Response Data**\
Response parameters expected in each billing model object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                               | Integer      | The billing model type ID.                       |
| name                             | String       | The billing model type name.                     |

```php
function getTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetTypes`](../../doc/models/get-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetTypes:';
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
      "name": "Bill by cycle"
    },
    {
      "id": 2,
      "name": "Bill by date"
    },
    {
      "id": 3,
      "name": "Bill by day"
    },
    {
      "id": 4,
      "name": "Bill by schedule"
    },
    {
      "id": 5,
      "name": "Bill by relative date"
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/types?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/types?page=1",
  "next_page_url": null,
  "path": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/types",
  "per_page": 15,
  "prev_page_url": null,
  "to": 5,
  "total": 5
}
```


# Get Frequency Types

Fetch a list of frequency types.

**Response Data**\
Response parameters expected in each frequency type object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                               | Integer      | The frequency type ID.                       |
| name                             | String       | The frequency type name.                     |

```php
function getFrequencyTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetFrequencyTypes`](../../doc/models/get-frequency-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getFrequencyTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetFrequencyTypes:';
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
      "name": "Monthly"
    },
    {
      "id": 2,
      "name": "Yearly"
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/frequencies_types?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/frequencies_types?page=1",
  "next_page_url": null,
  "path": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/frequencies_types",
  "per_page": 15,
  "prev_page_url": null,
  "to": 2,
  "total": 2
}
```


# Get Days

Fetch the days of the week.

**Response Data**\
Response parameters expected in each day object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                               | Integer      | The day ID.                       |
| name                             | String       | The day.                          |

```php
function getDays(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetDays`](../../doc/models/get-days.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getDays(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetDays:';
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
      "name": "Sunday"
    },
    {
      "id": 2,
      "name": "Monday"
    },
    {
      "id": 3,
      "name": "Tuesday"
    },
    {
      "id": 4,
      "name": "Wednesday"
    },
    {
      "id": 5,
      "name": "Thursday"
    },
    {
      "id": 6,
      "name": "Friday"
    },
    {
      "id": 7,
      "name": "Saturday"
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/days?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/days?page=1",
  "next_page_url": null,
  "path": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/days",
  "per_page": 15,
  "prev_page_url": null,
  "to": 7,
  "total": 7
}
```


# Get Weeks

Fetch weeks in a month.

**Response Data**\
Response parameters expected in each week object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                               | Integer      | The week ID.                       |
| name                             | String       | The week of a month.                          |

```php
function getWeeks(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetWeeks`](../../doc/models/get-weeks.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getWeeks(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetWeeks:';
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
      "name": "First"
    },
    {
      "id": 2,
      "name": "Second"
    },
    {
      "id": 3,
      "name": "Third"
    },
    {
      "id": 4,
      "name": "Fourth"
    },
    {
      "id": 5,
      "name": "Last"
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/weeks?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/weeks?page=1",
  "next_page_url": null,
  "path": "http://wade.dev2.limelightcrm.com/168998018/api/v2/billing_models/weeks",
  "per_page": 15,
  "prev_page_url": null,
  "to": 5,
  "total": 5
}
```


# Get Channels

Fetch a list of channel objects.

**Response Data**\
Response parameters expected in each channel object contained within the `data` field **array**:

| Field | Data Type | Description       |
| ----- | --------- | ----------------- |
| id    | Integer   | The channel ID.   |
| name  | String    | The channel name. |

```php
function getChannels(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetChannels`](../../doc/models/get-channels.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getChannels(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetChannels:';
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
      "name": "Affiliate"
    },
    {
      "id": 2,
      "name": "Email"
    },
    {
      "id": 3,
      "name": "Display"
    },
    {
      "id": 4,
      "name": "Print"
    },
    {
      "id": 5,
      "name": "Reseller"
    },
    {
      "id": 6,
      "name": "Search"
    },
    {
      "id": 7,
      "name": "Social"
    },
    {
      "id": 8,
      "name": "Telephone"
    },
    {
      "id": 9,
      "name": "TV"
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998116/api/campaigns/channels?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998116/api/campaigns/channels?page=1",
  "next_page_url": null,
  "path": "http://wade.dev2.limelightcrm.com/168998116/api/campaigns/channels",
  "per_page": 15,
  "prev_page_url": null,
  "to": 9,
  "total": 9
}
```


# Get Payment Methods

Fetch a list of campaign payment method objects.

**Response Data**\
Response parameters expected in each payment method object contained within the `data` field **array**:

| Field       | Data Type    | Description            |
| ----------- | ------------ | ---------------------- |
| id          | Integer      | The payment method ID. |
| name        | String       | The payment method name. |
| description | String       | The payment method description. |
| is_cc_brand | Integer Flag | Flag that determines whether or not the payment method is a credit card brand. |

```php
function getPaymentMethods(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetPaymentMethods`](../../doc/models/get-payment-methods.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getPaymentMethods(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetPaymentMethods:';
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
      "name": "ali_pay",
      "description": "AliPay",
      "is_cc_brand": 0
    },
    {
      "id": 2,
      "name": "amazonpay",
      "description": "AmazonPay",
      "is_cc_brand": 0
    },
    {
      "id": 3,
      "name": "amex",
      "description": "American Express",
      "is_cc_brand": 1
    },
    {
      "id": 4,
      "name": "applepay",
      "description": "Apple Pay",
      "is_cc_brand": 0
    },
    {
      "id": 5,
      "name": "argen_card",
      "description": "ArgenCard",
      "is_cc_brand": 0
    },
    {
      "id": 6,
      "name": "aura",
      "description": "Aura",
      "is_cc_brand": 1
    },
    {
      "id": 7,
      "name": "autogiro",
      "description": "Autogiro",
      "is_cc_brand": 0
    },
    {
      "id": 8,
      "name": "bacs",
      "description": "Bacs",
      "is_cc_brand": 0
    },
    {
      "id": 9,
      "name": "banamex",
      "description": "Banamex",
      "is_cc_brand": 0
    },
    {
      "id": 10,
      "name": "banco_brazil",
      "description": "Banco do Brasil",
      "is_cc_brand": 0
    },
    {
      "id": 11,
      "name": "banco_brazil_tef",
      "description": "Banco do Brasil Bank Transfer",
      "is_cc_brand": 0
    },
    {
      "id": 12,
      "name": "banco_chile",
      "description": "Banco de Chile",
      "is_cc_brand": 0
    },
    {
      "id": 13,
      "name": "banco_occidente",
      "description": "Banco de Occidente",
      "is_cc_brand": 0
    },
    {
      "id": 14,
      "name": "banrisul_tef",
      "description": "Banrisul Bank Transfer",
      "is_cc_brand": 0
    },
    {
      "id": 15,
      "name": "becs",
      "description": "BECS",
      "is_cc_brand": 0
    },
    {
      "id": 16,
      "name": "becsnz",
      "description": "BECS NZ",
      "is_cc_brand": 0
    },
    {
      "id": 17,
      "name": "betalingsservice",
      "description": "Betalingsservice",
      "is_cc_brand": 0
    },
    {
      "id": 18,
      "name": "bitcoin_pg",
      "description": "Bitcoin Paygate",
      "is_cc_brand": 0
    },
    {
      "id": 19,
      "name": "boleto",
      "description": "Boleto",
      "is_cc_brand": 0
    },
    {
      "id": 20,
      "name": "boleto_banco_do_bras",
      "description": "Boleto Banco do Brasil",
      "is_cc_brand": 0
    },
    {
      "id": 21,
      "name": "boleto_bradesco",
      "description": "Boleto Bradesco",
      "is_cc_brand": 0
    },
    {
      "id": 22,
      "name": "boleto_caixa_eco_fed",
      "description": "Boleto Caixa Economica Federal",
      "is_cc_brand": 0
    },
    {
      "id": 23,
      "name": "boleto_hsbc",
      "description": "Boleto HSBC",
      "is_cc_brand": 0
    },
    {
      "id": 24,
      "name": "boleto_itau",
      "description": "Boleto Itau",
      "is_cc_brand": 0
    },
    {
      "id": 25,
      "name": "boltpay",
      "description": "BoltPay",
      "is_cc_brand": 0
    },
    {
      "id": 26,
      "name": "bp_boleto",
      "description": "BrazilPay Boleto Bancario",
      "is_cc_brand": 0
    },
    {
      "id": 27,
      "name": "bradesco_tef",
      "description": "Bradesco Bank Transfer",
      "is_cc_brand": 0
    },
    {
      "id": 28,
      "name": "brazilpay",
      "description": "BrazilPay Bank Transfer",
      "is_cc_brand": 0
    },
    {
      "id": 29,
      "name": "brazil_charge_card",
      "description": "BrazilPay Charge Card",
      "is_cc_brand": 0
    },
    {
      "id": 30,
      "name": "cashu",
      "description": "CashU",
      "is_cc_brand": 0
    },
    {
      "id": 31,
      "name": "checking",
      "description": "Check",
      "is_cc_brand": 0
    },
    {
      "id": 32,
      "name": "cielo_amex",
      "description": "Cielo Amex",
      "is_cc_brand": 0
    },
    {
      "id": 33,
      "name": "cielo_diners",
      "description": "Cielo Diners",
      "is_cc_brand": 0
    },
    {
      "id": 34,
      "name": "cielo_elo",
      "description": "Cielo Elo",
      "is_cc_brand": 0
    },
    {
      "id": 35,
      "name": "cielo_mastercard",
      "description": "Cielo Mastercard",
      "is_cc_brand": 0
    },
    {
      "id": 36,
      "name": "cielo_visa",
      "description": "Cielo Visa",
      "is_cc_brand": 0
    },
    {
      "id": 37,
      "name": "coinz",
      "description": "mCoinz",
      "is_cc_brand": 0
    },
    {
      "id": 38,
      "name": "diners",
      "description": "Diners",
      "is_cc_brand": 1
    },
    {
      "id": 39,
      "name": "direct_payeu",
      "description": "DirectPayEU",
      "is_cc_brand": 0
    },
    {
      "id": 40,
      "name": "discover",
      "description": "Discover",
      "is_cc_brand": 1
    },
    {
      "id": 41,
      "name": "ebanxaccount",
      "description": "EBANX Account",
      "is_cc_brand": 0
    },
    {
      "id": 42,
      "name": "eb_boleto_bancario",
      "description": "Boleto Bancario EBANX",
      "is_cc_brand": 0
    },
    {
      "id": 43,
      "name": "eft_germany",
      "description": "ELV",
      "is_cc_brand": 0
    },
    {
      "id": 44,
      "name": "elo",
      "description": "ELO",
      "is_cc_brand": 0
    },
    {
      "id": 45,
      "name": "eps",
      "description": "EPS",
      "is_cc_brand": 0
    },
    {
      "id": 46,
      "name": "eurodebit",
      "description": "EuroDebit",
      "is_cc_brand": 0
    },
    {
      "id": 47,
      "name": "giro",
      "description": "Giro",
      "is_cc_brand": 0
    },
    {
      "id": 48,
      "name": "giropay",
      "description": "Giropay",
      "is_cc_brand": 0
    },
    {
      "id": 49,
      "name": "gocoin",
      "description": "GoCoin",
      "is_cc_brand": 0
    },
    {
      "id": 50,
      "name": "hipercard",
      "description": "Hipercard",
      "is_cc_brand": 1
    },
    {
      "id": 51,
      "name": "icepay",
      "description": "IcePay",
      "is_cc_brand": 0
    },
    {
      "id": 52,
      "name": "ideal",
      "description": "iDEAL",
      "is_cc_brand": 0
    },
    {
      "id": 53,
      "name": "itau_tef",
      "description": "Itau Bank Transfer",
      "is_cc_brand": 0
    },
    {
      "id": 54,
      "name": "maestro",
      "description": "Maestro",
      "is_cc_brand": 1
    },
    {
      "id": 55,
      "name": "master",
      "description": "Master Card",
      "is_cc_brand": 1
    },
    {
      "id": 56,
      "name": "mistercash",
      "description": "MisterCash",
      "is_cc_brand": 0
    },
    {
      "id": 57,
      "name": "my_bank",
      "description": "MyBank",
      "is_cc_brand": 0
    },
    {
      "id": 58,
      "name": "offline",
      "description": "Offline Payment",
      "is_cc_brand": 0
    },
    {
      "id": 59,
      "name": "pad",
      "description": "PAD",
      "is_cc_brand": 0
    },
    {
      "id": 60,
      "name": "paypal",
      "description": "PayPal",
      "is_cc_brand": 0
    },
    {
      "id": 61,
      "name": "pay_safe",
      "description": "PaySafe",
      "is_cc_brand": 0
    },
    {
      "id": 62,
      "name": "pay_u_boleto",
      "description": "Boleto Bancario",
      "is_cc_brand": 0
    },
    {
      "id": 63,
      "name": "poli",
      "description": "POLi",
      "is_cc_brand": 0
    },
    {
      "id": 64,
      "name": "przelewy24",
      "description": "Przelewy24",
      "is_cc_brand": 0
    },
    {
      "id": 65,
      "name": "qiwi",
      "description": "Qiwi",
      "is_cc_brand": 0
    },
    {
      "id": 66,
      "name": "redecard_webs_master",
      "description": "Redecard Webservice Mastercard",
      "is_cc_brand": 1
    },
    {
      "id": 67,
      "name": "redecard_webs_visa",
      "description": "Redecard Webservice Visa",
      "is_cc_brand": 1
    },
    {
      "id": 68,
      "name": "safetypay",
      "description": "SafetyPay",
      "is_cc_brand": 0
    },
    {
      "id": 69,
      "name": "sepa",
      "description": "SEPA",
      "is_cc_brand": 0
    },
    {
      "id": 70,
      "name": "sofort_uberweisung",
      "description": "SOFORT Uberweisung",
      "is_cc_brand": 0
    },
    {
      "id": 71,
      "name": "solo",
      "description": "Solo",
      "is_cc_brand": 1
    },
    {
      "id": 72,
      "name": "switch",
      "description": "Switch",
      "is_cc_brand": 1
    },
    {
      "id": 73,
      "name": "teleingreso",
      "description": "Teleingreso",
      "is_cc_brand": 0
    },
    {
      "id": 74,
      "name": "tenpay",
      "description": "TenPay",
      "is_cc_brand": 0
    },
    {
      "id": 75,
      "name": "trustpay",
      "description": "TrustPay",
      "is_cc_brand": 0
    },
    {
      "id": 76,
      "name": "union_pay",
      "description": "UnionPay",
      "is_cc_brand": 0
    },
    {
      "id": 77,
      "name": "verkkopankki",
      "description": "Verkkopankki",
      "is_cc_brand": 0
    },
    {
      "id": 78,
      "name": "visa",
      "description": "Visa",
      "is_cc_brand": 1
    },
    {
      "id": 79,
      "name": "jcb",
      "description": "JCB",
      "is_cc_brand": 1
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998116/api/campaigns/payment_methods?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998116/api/campaigns/payment_methods?page=1",
  "next_page_url": null,
  "path": "http://wade.dev2.limelightcrm.com/168998116/api/campaigns/payment_methods",
  "per_page": 100,
  "prev_page_url": null,
  "to": 79,
  "total": 79
}
```


# Get Coupon Types

Fetch a list of all coupon types

**Response Data**\
Response parameters expected in coupon type object contained within the `data` field **array**:

| Field | Data Type | Description  
| --------------------------------------- | ------------ | -------------------------------------- |
| id | Integer | The coupon type ID.  
| name | String | The coupon type name.

```php
function getCouponTypes(string $domain, string $v2Ext): ApiResponse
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

$metaController = $client->getMetaController();
$apiResponse = $metaController->getCouponTypes(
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


# Get Coupon Discount Types

Fetch a list of all coupon discount types

**Response Data**\
Response parameters expected in coupon discount type object contained within the `data` field **array**:

| Field | Data Type | Description  
| --------------------------------------- | ------------ | -------------------------------------- |
| id | Integer | The coupon discount type ID.  
| name | String | The coupon discount type name.

```php
function getCouponDiscountTypes(string $domain, string $v2Ext): ApiResponse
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

$metaController = $client->getMetaController();
$apiResponse = $metaController->getCouponDiscountTypes(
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


# Get Coupon Discount Behavior Types

Fetch a list of all coupon discount behavior types

**Response Data**\
Response parameters expected in coupon discount behavior type object contained within the `data` field **array**:

| Field | Data Type | Description
| --------------------------------------- | ------------ | -------------------------------------- |
| id | Integer | The coupon discount behavior type ID.
| name | String | The coupon discount behavior type name.

```php
function getCouponDiscountBehaviorTypes(string $domain, string $v2Ext): ApiResponse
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

$metaController = $client->getMetaController();
$apiResponse = $metaController->getCouponDiscountBehaviorTypes(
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


# Get Offer Types

Fetch a list of all the offer types.

**Response Data**\
Response parameters expected in each response object contained within the `data` field **array**:

| Field | Data Type | Description |
| - | - | - |
| id | Integer | The offer ID.
| name | String | The offer name.  
| is_active | Integer Flag | The offer active status.  
| smc_active | Integer Flag | The System Module Control is enabled

```php
function getOfferTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetOfferTypes`](../../doc/models/get-offer-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getOfferTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetOfferTypes:';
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
      "name": "Standard"
    },
    {
      "id": 2,
      "name": "Prepaid"
    },
    {
      "id": 3,
      "name": "Seasonal"
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998151/api/offers/types?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998151/api/offers/types?page=1",
  "next_page_url": null,
  "path": "http://wade.dev2.limelightcrm.com/168998151/api/offers/types",
  "per_page": 15,
  "prev_page_url": null,
  "to": 3,
  "total": 3
}
```


# Get Cycle Types

Fetch a list of cycle type objects.

**Response Data**\
Response parameters expected in the cycle types object contained within the data field **array**:

| Field | Data Type | Description |
| - | - | - |
| id  | Integer | The cycle type ID.  
| name | String | The cycle type

```php
function getCycleTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetCycleTypes`](../../doc/models/get-cycle-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getCycleTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetCycleTypes:';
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
      "name": "Self Recurring"
    },
    {
      "id": 2,
      "name": "Custom Recurring"
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998151/api/offers/cycle_types?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998151/api/offers/cycle_types?page=1",
  "next_page_url": null,
  "path": "http://wade.dev2.limelightcrm.com/168998151/api/offers/cycle_types",
  "per_page": 15,
  "prev_page_url": null,
  "to": 2,
  "total": 2
}
```


# Get Terminating Cycle Types

Fetch a list of all the terminating cycle types.

**Response Data**\
Response parameters expected in custom field object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The terminating cycle type ID.
| name | String | The terminating cycle type name.
| description | String | The terminating cycle type.

```php
function getTerminatingCycleTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetTerminatingCycleTypes`](../../doc/models/get-terminating-cycle-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getTerminatingCycleTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetTerminatingCycleTypes:';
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
      "name": "Hold",
      "description": "On the last cycle place the subscription on hold"
    },
    {
      "id": 2,
      "name": "Self recur",
      "description": "On the last cycle continue to recur to the most recent product on the subscription"
    },
    {
      "id": 3,
      "name": "Recur to product",
      "description": "On the last cycle recur to a configured product and place the subscription on hold"
    },
    {
      "id": 4,
      "name": "Restart",
      "description": "On the last cycle restart the subscription chain"
    },
    {
      "id": 5,
      "name": "Complete",
      "description": "On the last cycle the subscription is complete"
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998151/api/offers/terminating_cycle_types?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998151/api/offers/terminating_cycle_types?page=1",
  "next_page_url": null,
  "path": "http://wade.dev2.limelightcrm.com/168998151/api/offers/terminating_cycle_types",
  "per_page": 15,
  "prev_page_url": null,
  "to": 5,
  "total": 5
}
```


# Get Bundle Types

Fetch a list of product bundle types.

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type | Description           |
| ---------------- | --------- | --------------------- |
| id               | Integer   | The bundle type ID.   |
| name             | String    | The bundle type name. |

```php
function getBundleTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetBundleTypes`](../../doc/models/get-bundle-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getBundleTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetBundleTypes:';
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
      "name": "Pre-built"
    },
    {
      "id": 2,
      "name": "Custom Built"
    }
  ]
}
```


# Get Price Types

Fetch a list of product bundle price types.

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type | Description                 |
| ---------------- | --------- | --------------------------- |
| id               | Integer   | The bundle price type ID.   |
| name             | String    | The bundle price type name. |

```php
function getPriceTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetPriceTypes`](../../doc/models/get-price-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getPriceTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetPriceTypes:';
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
      "name": "Fixed"
    },
    {
      "id": 2,
      "name": "Per Item"
    },
    {
      "id": 3,
      "name": "Product Price"
    }
  ]
}
```


# Get Weight Types

Fetch a list of product weight types.

**Response Data**\
Response parameters contained within the `data` field **array**:

| Field            | Data Type | Description                           |
| ---------------- | --------- | ------------------------------------- |
| id               | Integer   | The product weight type ID.           |
| name             | String    | The product weight type name.         |
| abbreviation     | String    | The product weight type abbreviation. |

```php
function getWeightTypes(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetWeightTypes`](../../doc/models/get-weight-types.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$metaController = $client->getMetaController();
$apiResponse = $metaController->getWeightTypes(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetWeightTypes:';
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
      "name": "ounces",
      "abbreviation": "oz"
    },
    {
      "id": 2,
      "name": "pounds",
      "abbreviation": "lbs"
    },
    {
      "id": 3,
      "name": "grams",
      "abbreviation": "g"
    },
    {
      "id": 4,
      "name": "kilograms",
      "abbreviation": "kg"
    },
    {
      "id": 5,
      "name": "miligrams",
      "abbreviation": "mg"
    }
  ]
}
```

