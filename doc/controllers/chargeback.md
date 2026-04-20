# Chargeback

```php
$chargebackController = $client->getChargebackController();
```

## Class Name

`ChargebackController`


# Add Representment

Create one or multiple representment cases.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| representments | Required | \- | Array | Array of representment objects. |
| representments.\*.provider_transaction_id | Required | \- | String | The transaction ID in the provider. |
| representments.\*.provider_mid | Optional | \- | String | The MID in the provider. |
| representments.\*.provider_alias | Optional | \- | String | The alias of the provider. |
| representments.\*.gateway_id | Optional | \- | Integer | Gateway ID associated to the transaction. |
| representments.\*.order_id | Required | \- | String | The order ID associated to the transaction in sticky. |
| representments.\*.reason_code | Required | \- | String | The reason code associated with the transaction. |
| representments.\*.reason_category | Optional | \- | String | The reason category. |
| representments.\*.case_number | Optional | \- | String | The case number associated to the transaction. |
| representments.\*.posted_date_in | Optional | \- | String: Date format(`Y-m-d`) | The date the transaction was posted. |
| representments.\*.transaction_date_in | Optional | \- | String: Date format(`Y-m-d`) | The date the transaction was created. |
| representments.\*.dispute_amount | Optional | \- | Float | The amount being disputed. |
| representments.\*.first_name | Optional | \- | String | The first name of the customer. |
| representments.\*.last_name | Optional | \- | String | The last name of the customer. |
| representments.\*.billing_address_1 | Optional | \- | String | The billing address 1 of the customer. |
| representments.\*.billing_city | Optional | \- | String | The billing city of the customer. |
| representments.\*.billing_state | Optional | \- | String | The billing state of the customer. |
| representments.\*.billing_zip | Optional | \- | String | The billing zip of the customer. |
| representments.\*.currency | Optional | \- | String | The currency of the transaction. |
| representments.\*.ip_address | Optional | \- | String | The ip address of the customer. |
| representments.\*.provider_status | Optional | \- | String | The status of the case. |
| representments.\*.provider_verdict | Optional | \- | String | The verdict of the case. |
| representments.\*.case_type | Optional | \- | String | The type of case. |

```php
function addRepresentment(
    string $platformKey,
    AddRepresentmentRequest $body,
    string $domain,
    string $v2Ext
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `platformKey` | `string` | Header, Required | - |
| `body` | [`AddRepresentmentRequest`](../../doc/models/add-representment-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$platformKey = 'Platform-Key2';

$body = AddRepresentmentRequestBuilder::init(
    [
        RepresentmentBuilder::init(
            '123abc',
            'mid123',
            'Alias',
            123,
            'sticky orders_id',
            '21asc',
            'category',
            '123abc',
            '2022-01-23',
            '2022-01-22',
            12,
            'John',
            'Doe',
            '123 Street',
            'Tampa',
            'Florida',
            '33584',
            'USD',
            '255.255.255.255',
            'Created',
            'Accepted',
            'Type'
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$chargebackController = $client->getChargebackController();
$apiResponse = $chargebackController->addRepresentment(
    $platformKey,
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

