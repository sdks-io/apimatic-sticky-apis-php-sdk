# Interests

```php
$interestsController = $client->getInterestsController();
```

## Class Name

`InterestsController`

## Methods

* [Get Contact Interests](../../doc/controllers/interests.md#get-contact-interests)
* [Create Contact Interest](../../doc/controllers/interests.md#create-contact-interest)


# Get Contact Interests

Fetch a list of all interests to products by the customer ID

**Response Data**\
Response parameters expected in interest object contained within the `data` field **array**:

| Field | Data Type | Description
| - | - | - |
| contact_id | Integer | The contact ID.
| entity_type_id | Integer | The entity type ID. 3 is for the product entity type
| entity_id | Integer | The entity ID. The product ID for the product entity type
| type_id | Integer | The type ID. 2 is for the interest

```php
function getContactInterests(string $domain, string $v2Ext, string $contactId): ApiResponse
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

$interestsController = $client->getInterestsController();
$apiResponse = $interestsController->getContactInterests(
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


# Create Contact Interest

Create a contact interest to a product by Contact ID

**Request Data**\
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description
| - | - | - | - | - |
| type | Required | - | String | The entity type name, which has to be `product`
| id | Required | - | Integer | The entity ID. The product ID for the product entity type

```php
function createContactInterest(
    CreateContactInterestRequest $body,
    string $domain,
    string $v2Ext,
    string $contactId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateContactInterestRequest`](../../doc/models/create-contact-interest-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `contactId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = CreateContactInterestRequestBuilder::init(
    'product',
    148
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$contactId = 'contact_id4';

$interestsController = $client->getInterestsController();
$apiResponse = $interestsController->createContactInterest(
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
    echo 'void:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

