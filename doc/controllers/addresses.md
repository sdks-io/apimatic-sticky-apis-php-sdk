# Addresses

```php
$addressesController = $client->getAddressesController();
```

## Class Name

`AddressesController`

## Methods

* [Get Countries](../../doc/controllers/addresses.md#get-countries)
* [Get Country S States](../../doc/controllers/addresses.md#get-country-s-states)
* [Get Addresses](../../doc/controllers/addresses.md#get-addresses)
* [Create Address](../../doc/controllers/addresses.md#create-address)
* [Delete Address](../../doc/controllers/addresses.md#delete-address)
* [Update Address](../../doc/controllers/addresses.md#update-address)
* [Get Address](../../doc/controllers/addresses.md#get-address)


# Get Countries

Fetch a list of all countries

**Response Data**\
Response parameters expected in country object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The country ID.
| name | String | The country's name.
| calling_code | String | The country's calling code.
| iso_numeric | Integer | The numeric ISO of the country.
| iso_2 | String | The ISO 2 letters. Country abbreviation.
| iso_3 | String | The ISO 3 letters.

```php
function getCountries(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetCountries`](../../doc/models/get-countries.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$addressesController = $client->getAddressesController();
$apiResponse = $addressesController->getCountries(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetCountries:';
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
      "iso_numeric": 4,
      "calling_code": "93",
      "id": 1,
      "name": "Afghanistan",
      "iso_2": "AF",
      "iso_3": "AFG"
    },
    {
      "iso_numeric": 8,
      "calling_code": "355",
      "id": 2,
      "name": "Albania",
      "iso_2": "AL",
      "iso_3": "ALB"
    },
    {
      "iso_numeric": 12,
      "calling_code": "213",
      "id": 3,
      "name": "Algeria",
      "iso_2": "DZ",
      "iso_3": "DZA"
    },
    {
      "iso_numeric": 16,
      "calling_code": "1",
      "id": 4,
      "name": "American Samoa",
      "iso_2": "AS",
      "iso_3": "ASM"
    },
    {
      "iso_numeric": 20,
      "calling_code": "376",
      "id": 5,
      "name": "Andorra",
      "iso_2": "AD",
      "iso_3": "AND"
    },
    {
      "iso_numeric": 24,
      "calling_code": "244",
      "id": 6,
      "name": "Angola",
      "iso_2": "AO",
      "iso_3": "AGO"
    },
    {
      "iso_numeric": 660,
      "calling_code": "1",
      "id": 7,
      "name": "Anguilla",
      "iso_2": "AI",
      "iso_3": "AIA"
    },
    {
      "iso_numeric": 10,
      "calling_code": "",
      "id": 8,
      "name": "Antarctica",
      "iso_2": "AQ",
      "iso_3": "ATA"
    },
    {
      "iso_numeric": 28,
      "calling_code": "1",
      "id": 9,
      "name": "Antigua and Barbuda",
      "iso_2": "AG",
      "iso_3": "ATG"
    },
    {
      "iso_numeric": 32,
      "calling_code": "54",
      "id": 10,
      "name": "Argentina",
      "iso_2": "AR",
      "iso_3": "ARG"
    },
    {
      "iso_numeric": 51,
      "calling_code": "374",
      "id": 11,
      "name": "Armenia",
      "iso_2": "AM",
      "iso_3": "ARM"
    },
    {
      "iso_numeric": 533,
      "calling_code": "297",
      "id": 12,
      "name": "Aruba",
      "iso_2": "AW",
      "iso_3": "ABW"
    },
    {
      "iso_numeric": 36,
      "calling_code": "61",
      "id": 13,
      "name": "Australia",
      "iso_2": "AU",
      "iso_3": "AUS"
    },
    {
      "iso_numeric": 40,
      "calling_code": "43",
      "id": 14,
      "name": "Austria",
      "iso_2": "AT",
      "iso_3": "AUT"
    },
    {
      "iso_numeric": 31,
      "calling_code": "994",
      "id": 15,
      "name": "Azerbaijan",
      "iso_2": "AZ",
      "iso_3": "AZE"
    }
  ],
  "first_page_url": "http://wade.dev.limelightcrm.com/167298207/api/contacts/countries?page=1",
  "from": 1,
  "last_page": 18,
  "last_page_url": "http://wade.dev.limelightcrm.com/167298207/api/contacts/countries?page=18",
  "next_page_url": "http://wade.dev.limelightcrm.com/167298207/api/contacts/countries?page=2",
  "path": "http://wade.dev.limelightcrm.com/167298207/api/contacts/countries",
  "per_page": 15,
  "prev_page_url": null,
  "to": 15,
  "total": 257
}
```


# Get Country S States

Fetch a list of all states by the country ID

**Response Data**\
Response parameters expected in state object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| name | String | The state's name.
| value | String | The state abbreviation.

```php
function getCountrySStates(string $domain, string $v2Ext, string $countryId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `countryId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$countryId = 'country_id6';

$addressesController = $client->getAddressesController();
$apiResponse = $addressesController->getCountrySStates(
    $domain,
    $v2Ext,
    $countryId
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


# Get Addresses

Fetch a list of all addresses by the contact ID

**Response Data**\
Response parameters expected in address object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The ID.
| uuid | String | The UUID of the address object.
| first_name | String | The first name.
| last_name | String | The last name.
| email | String | The email.
| phone | String | The phone unformatted.
| phone_key | String | The phone. Digits only.
| street | String | The street address. Address 1.
| street_2 | String | The apartment, suite, unit number, or other address designation that is not part of the physical address. Address 2.
| city | String | The city.
| state | String | The state abbreviation.
| zip | String | The zip.
| is_default | Integer Flag | Determines whether or not the address is set to be as default address.
| created_at | String | A timestamp that represents when the address was created.
| updated_at | String | A timestamp that represents when the address was updated.
| deleted_at | String | A timestamp that represents when the address was deleted.
| country | String | The country abbreviation.
| creator | Object | Object that contains data pertaining to the admin user that created the address.
| creator.department_id | Integer | Department ID associated with the admin user.
| creator.timezone | String | The admin user timezone.
| creator.id | Integer | The admin user ID.
| creator.is_active | Integer Flag | The admin user active status.
| creator.name | String | The admin user name.
| creator.email | String | The admin user email.
| creator.call_center_provider_id | Integer | The call center provider ID associated with the admin user.
| updator | Object | Object that contains data pertaining to the admin user that last updated the address.
| updator.department_id | Integer | Department ID associated with the admin user.
| updator.timezone | String | The admin user timezone.
| updator.id | Integer | The admin user ID.
| updator.is_active | Integer Flag | The admin user active status.
| updator.name | String | The admin user name.
| updator.email | String | The admin user email.
| updator.call_center_provider_id | Integer | The call center provider ID associated with the admin user.

```php
function getAddresses(string $domain, string $v2Ext, string $contactId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetAddresses`](../../doc/models/get-addresses.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$addressesController = $client->getAddressesController();
$apiResponse = $addressesController->getAddresses(
    $domain,
    $v2Ext,
    $contactId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetAddresses:';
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
      "id": 6,
      "first_name": "Herminia",
      "last_name": "Wilkinson",
      "email": "tpollich@example.org",
      "phone": "960-693-7552",
      "street": "9175 Corwin Expressway Fork",
      "street_2": null,
      "city": "New Rosalia",
      "state": "RI",
      "zip": "92348-5904",
      "is_default": 0,
      "created_at": "2019-06-10 13:30:20",
      "updated_at": "2019-06-10 13:56:35",
      "deleted_at": null,
      "country": "US",
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Senior Developer",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0
      },
      "updator": null
    },
    {
      "id": 7,
      "first_name": "Eugene",
      "last_name": "Stark",
      "email": "tpollich@example.org",
      "phone": "(595)770-9458",
      "street": "139 Pfeffer Green Station",
      "street_2": null,
      "city": "New Pamela",
      "state": "MO",
      "zip": "57927",
      "is_default": 0,
      "created_at": "2019-06-10 13:31:28",
      "updated_at": "2019-06-10 13:56:35",
      "deleted_at": null,
      "country": "US",
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Senior Developer",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0
      },
      "updator": null
    },
    {
      "id": 8,
      "first_name": "Ray",
      "last_name": "Zboncak",
      "email": "tpollich@example.org",
      "phone": "(874)963-3240",
      "street": "48294 Barton Pike Trace",
      "street_2": null,
      "city": "Leanneside",
      "state": "NM",
      "zip": "48857",
      "is_default": 0,
      "created_at": "2019-06-10 13:32:43",
      "updated_at": "2019-06-10 13:56:35",
      "deleted_at": null,
      "country": "US",
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Senior Developer",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0
      },
      "updator": null
    },
    {
      "id": 9,
      "first_name": "Liam",
      "last_name": "Cormier",
      "email": "tpollich@example.org",
      "phone": "1-701-593-2989",
      "street": "887 Konopelski Port Lock",
      "street_2": null,
      "city": "South Ophelia",
      "state": "MO",
      "zip": "46431",
      "is_default": 0,
      "created_at": "2019-06-10 13:33:58",
      "updated_at": "2019-06-10 13:56:35",
      "deleted_at": null,
      "country": "US",
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Senior Developer",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0
      },
      "updator": null
    },
    {
      "id": 10,
      "first_name": "Verona",
      "last_name": "Mosciski",
      "email": "tpollich@example.org",
      "phone": "7083276053",
      "street": "939 Kovacek Canyon Terrace",
      "street_2": null,
      "city": "Maciburgh",
      "state": "OH",
      "zip": "46915",
      "is_default": 0,
      "created_at": "2019-06-10 13:42:08",
      "updated_at": "2019-06-10 13:56:35",
      "deleted_at": null,
      "country": "US",
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Senior Developer",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0
      },
      "updator": null
    },
    {
      "id": 11,
      "first_name": "Priscilla",
      "last_name": "Beer",
      "email": "tpollich@example.org",
      "phone": "(349)563-8771",
      "street": "6835 Korey Mountains Row",
      "street_2": null,
      "city": "West Meda",
      "state": "DC",
      "zip": "49153-8962",
      "is_default": 0,
      "created_at": "2019-06-10 13:56:07",
      "updated_at": "2019-06-10 13:56:35",
      "deleted_at": null,
      "country": "US",
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Senior Developer",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0
      },
      "updator": null
    },
    {
      "id": 12,
      "first_name": "Zora",
      "last_name": "Eichmann",
      "email": "tpollich@example.org",
      "phone": "1-990-476-8259",
      "street": "7299 Hickle Extensions Vista",
      "street_2": null,
      "city": "New Wiley",
      "state": "RI",
      "zip": "28016",
      "is_default": 0,
      "created_at": "2019-06-10 13:56:33",
      "updated_at": "2019-06-10 13:56:35",
      "deleted_at": null,
      "country": "US",
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Senior Developer",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0
      },
      "updator": null
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/165302121/api/contacts/27051/addresses?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/165302121/api/contacts/27051/addresses?page=1",
  "next_page_url": null,
  "path": "http://wade.dev2.limelightcrm.com/165302121/api/contacts/27051/addresses",
  "per_page": 15,
  "prev_page_url": null,
  "to": 7,
  "total": 7
}
```


# Create Address

Create a new address by the customer ID

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| first_name | Optional | - | String | The first name.
| last_name | Optional | - | Required | - | String | The last name.
| email | Optional | - | String | The email.
| phone | Required | - | String | The phone formatted.
| street | Required | - | String | The street address. Address 1.
| street_2 | Optional | - | String | The apartment, suite, unit number, or other address designation that is not part of the physical address. Address 2.
| city | Required | - | String | The city.
| state | Required | - | String | The state abbreviation.
| zip | Required | - | String | The zip.
| is_default | Optional | - | Integer Flag | Determines whether or not the address is set to be as default address. Default is 1 for a first address and 0 for any additional one.
| allow_duplicates | Optional | true | Boolean Flag | Determines whether or not to allow the creation of duplicate address records for this contact.
| country_id | Required | - | Integer | The country ID.

```php
function createAddress(
    CreateAddressRequest $body,
    string $domain,
    string $v2Ext,
    string $contactId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateAddressRequest`](../../doc/models/create-address-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CreateAddressWithCustomEmail`](../../doc/models/create-address-with-custom-email.md).

## Example Usage

```php
$body = CreateAddressRequestBuilder::init(
    'testing@test.com',
    '(639)470-8509',
    '123 Main St',
    'Apt 111',
    'Hudsonton',
    'CT',
    '00502',
    223,
    'Delphine',
    'Conn',
    1
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$addressesController = $client->getAddressesController();
$apiResponse = $addressesController->createAddress(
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
    echo 'CreateAddressWithCustomEmail:';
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
    "id": 27051,
    "email": "tpollich@example.org",
    "origin_id": 0,
    "is_member": 0,
    "created_at": "2019-06-10 08:22:28",
    "custom_fields": [],
    "addresses": [
      {
        "id": 6,
        "first_name": "Herminia",
        "last_name": "Wilkinson",
        "email": "tpollich@example.org",
        "phone": "960-693-7552",
        "street": "9175 Corwin Expressway Fork",
        "street_2": null,
        "city": "New Rosalia",
        "state": "RI",
        "zip": "92348-5904",
        "is_default": 0,
        "created_at": "2019-06-10 13:30:20",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": null,
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0
        },
        "updator": null
      },
      {
        "id": 7,
        "first_name": "Eugene",
        "last_name": "Stark",
        "email": "tpollich@example.org",
        "phone": "(595)770-9458",
        "street": "139 Pfeffer Green Station",
        "street_2": null,
        "city": "New Pamela",
        "state": "MO",
        "zip": "57927",
        "is_default": 0,
        "created_at": "2019-06-10 13:31:28",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": null,
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0
        },
        "updator": null
      },
      {
        "id": 8,
        "first_name": "Ray",
        "last_name": "Zboncak",
        "email": "tpollich@example.org",
        "phone": "(874)963-3240",
        "street": "48294 Barton Pike Trace",
        "street_2": null,
        "city": "Leanneside",
        "state": "NM",
        "zip": "48857",
        "is_default": 0,
        "created_at": "2019-06-10 13:32:43",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": null,
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0
        },
        "updator": null
      },
      {
        "id": 9,
        "first_name": "Liam",
        "last_name": "Cormier",
        "email": "tpollich@example.org",
        "phone": "1-701-593-2989",
        "street": "887 Konopelski Port Lock",
        "street_2": null,
        "city": "South Ophelia",
        "state": "MO",
        "zip": "46431",
        "is_default": 0,
        "created_at": "2019-06-10 13:33:58",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": null,
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0
        },
        "updator": null
      },
      {
        "id": 10,
        "first_name": "Verona",
        "last_name": "Mosciski",
        "email": "tpollich@example.org",
        "phone": "7083276053",
        "street": "939 Kovacek Canyon Terrace",
        "street_2": null,
        "city": "Maciburgh",
        "state": "OH",
        "zip": "46915",
        "is_default": 0,
        "created_at": "2019-06-10 13:42:08",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": null,
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0
        },
        "updator": null
      },
      {
        "id": 11,
        "first_name": "Priscilla",
        "last_name": "Beer",
        "email": "tpollich@example.org",
        "phone": "(349)563-8771",
        "street": "6835 Korey Mountains Row",
        "street_2": null,
        "city": "West Meda",
        "state": "DC",
        "zip": "49153-8962",
        "is_default": 0,
        "created_at": "2019-06-10 13:56:07",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": null,
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0
        },
        "updator": null
      },
      {
        "id": 12,
        "first_name": "Zora",
        "last_name": "Eichmann",
        "email": "tpollich@example.org",
        "phone": "1-990-476-8259",
        "street": "7299 Hickle Extensions Vista",
        "street_2": null,
        "city": "New Wiley",
        "state": "RI",
        "zip": "28016",
        "is_default": 0,
        "created_at": "2019-06-10 13:56:33",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": null,
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0
        },
        "updator": null
      },
      {
        "id": 13,
        "first_name": "Delphine",
        "last_name": "Conn",
        "email": "tpollich@example.org",
        "phone": "(639)470-8509",
        "street": "7422 Dare Dale Vista",
        "street_2": null,
        "city": "Hudsonton",
        "state": "CT",
        "zip": "00502",
        "is_default": 0,
        "created_at": "2019-06-10 14:00:35",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": null,
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0
        },
        "updator": null
      },
      {
        "id": 14,
        "first_name": "Delphine",
        "last_name": "Conn",
        "email": "testing@test.com",
        "phone": "(639)470-8509",
        "street": "7422 Dare Dale Vista",
        "street_2": null,
        "city": "Hudsonton",
        "state": "CT",
        "zip": "00502",
        "is_default": 1,
        "created_at": "2019-06-10 14:03:38",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": null,
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0
        },
        "updator": null
      }
    ]
  }
}
```


# Delete Address

Delete an existing address attached to the customer

```php
function deleteAddress(string $domain, string $v2Ext, string $contactId, string $addressId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |
| `addressId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteAddress`](../../doc/models/delete-address.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$addressId = 'address_id0';

$addressesController = $client->getAddressesController();
$apiResponse = $addressesController->deleteAddress(
    $domain,
    $v2Ext,
    $contactId,
    $addressId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteAddress:';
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


# Update Address

Update an existing address by the contact and address IDs

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| first_name | Optional | - | String | The first name.
| last_name | Optional | - | Required | - | String | The last name.
| email | Optional | - | String | The email.
| phone | Optional | - | String | The phone formatted.
| street | Optional | - | String | The street address. Address 1.
| street_2 | Optional | - | String | The apartment, suite, unit number, or other address designation that is not part of the physical address. Address 2.
| city | Optional | - | String | The city.
| state | Optional | - | String | The state abbreviation.
| zip | Optional | - | String | The zip.
| is_default | Optional | - | Integer Flag | Determines whether or not the address is set to be as default address. Default is 1 for a first address and 0 for any additional one.
| country_id | Optional | - | Integer | The country ID.

```php
function updateAddress(
    UpdateAddressRequest $body,
    string $domain,
    string $v2Ext,
    string $contactId,
    string $addressId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateAddressRequest`](../../doc/models/update-address-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |
| `addressId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateAddress`](../../doc/models/update-address.md).

## Example Usage

```php
$body = UpdateAddressRequestBuilder::init(
    'new@email.com',
    '(639)470-8510',
    '7422 Dare Dale Vista Rd',
    'Unit 123',
    'Hudsonton',
    'CT',
    '00502',
    223,
    'Delphina',
    'Conns',
    1
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$addressId = 'address_id0';

$addressesController = $client->getAddressesController();
$apiResponse = $addressesController->updateAddress(
    $body,
    $domain,
    $v2Ext,
    $contactId,
    $addressId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateAddress:';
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
    "id": 6,
    "first_name": "Delphina",
    "last_name": "Conns",
    "email": "new@email.com",
    "phone": "(639)470-8510",
    "street": "7422 Dare Dale Vista Rd",
    "street_2": "Unit 123",
    "city": "Hudsonton",
    "state": "CT",
    "zip": "00502",
    "is_default": 1,
    "created_at": "2019-06-10 13:30:20",
    "updated_at": "2019-06-10 14:05:42",
    "deleted_at": null,
    "country": "US",
    "creator": {
      "department_id": 3,
      "id": 2,
      "is_active": 1,
      "name": "Senior Developer",
      "email": "developers@limelightcrm.com",
      "call_center_provider_id": 0
    },
    "updator": {
      "department_id": 3,
      "id": 2,
      "is_active": 1,
      "name": "Senior Developer",
      "email": "developers@limelightcrm.com",
      "call_center_provider_id": 0
    }
  }
}
```


# Get Address

Fetch a specific address object by ID.

**Response Data**\
Response parameters expected in address object contained within the `data` field **object**:

| Field | Data Type | Description
| - | - | - |
| id | Integer | The ID.
| uuid | String | The UUID of the address object.
| first_name | String | The first name.
| last_name | String | The last name.
| email | String | The email.
| phone | String | The phone formatted.
| phone_key | String | The phone unformatted. Digits only.
| street | String | The street address. Address 1.
| street_2 | String | The apartment, suite, unit number, or other address designation that is not part of the physical address. Address 2.
| city | String | The city.
| state | String | The state abbreviation.
| zip | String | The zip.
| is_default | Integer Flag | Determines whether or not the address is set to be as default address.
| created_at | String | A timestamp that represents when the address was created.
| updated_at | String | A timestamp that represents when the address was updated.
| deleted_at | String | A timestamp that represents when the address was deleted.
| country | String | The country abbreviation.
| creator | Object | Object that contains data pertaining to the admin user that created the address.
| creator.department_id | Integer | Department ID associated with the admin user.
| creator.timezone | String | The admin user timezone.
| creator.id | Integer | The admin user ID.
| creator.is_active | Integer Flag | The admin user active status.
| creator.name | String | The admin user name.
| creator.email | String | The admin user email.
| creator.call_center_provider_id | Integer | The call center provider ID associated with the admin user.
| updator | Object | Object that contains data pertaining to the admin user that last updated the address.
| updator.department_id | Integer | Department ID associated with the admin user.
| updator.timezone | String | The admin user timezone.
| updator.id | Integer | The admin user ID.
| updator.is_active | Integer Flag | The admin user active status.
| updator.name | String | The admin user name.
| updator.email | String | The admin user email.
| updator.call_center_provider_id | Integer | The call center provider ID associated with the admin user.

```php
function getAddress(string $domain, string $v2Ext, string $contactId, string $addressId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |
| `addressId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetAddress`](../../doc/models/get-address.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$addressId = 'address_id0';

$addressesController = $client->getAddressesController();
$apiResponse = $addressesController->getAddress(
    $domain,
    $v2Ext,
    $contactId,
    $addressId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetAddress:';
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
    "id": 6,
    "first_name": "Herminia",
    "last_name": "Wilkinson",
    "email": "tpollich@example.org",
    "phone": "960-693-7552",
    "street": "9175 Corwin Expressway Fork",
    "street_2": null,
    "city": "New Rosalia",
    "state": "RI",
    "zip": "92348-5904",
    "is_default": 0,
    "created_at": "2019-06-10 13:30:20",
    "updated_at": "2019-06-10 14:00:35",
    "deleted_at": null,
    "country": "US",
    "creator": {
      "department_id": 3,
      "id": 2,
      "is_active": 1,
      "name": "Senior Developer",
      "email": "developers@limelightcrm.com",
      "call_center_provider_id": 0
    },
    "updator": null
  }
}
```

