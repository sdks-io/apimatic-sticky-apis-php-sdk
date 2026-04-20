# Payment Router

```php
$paymentRouterController = $client->getPaymentRouterController();
```

## Class Name

`PaymentRouterController`


# Payment Router Gateways

Fetch payment router's associated gateways.

#### Request Parameters

| Parameter | Example | Required | Comments |
| --- | --- | --- | --- |
| `page` | 1 | optional | Page number of the gateway list |
| per_page | 15 | optional | Number of gateways to list per page.  <br>**Maximum limit : 100** |
| `gateway_status` | 1 | optional | 1 or 0, if need payment gateway status in response or not |

#### Response Data

Response parameters expected in object contained within the `data` field:

| Field | Data Type | Description |
| --- | --- | --- |
| lbc_id | Integer | The ID of payment router. |
| gateway_id | Integer | The ID of gateway profile associated with the payment router |
| monthly_cap | Integer | This is the monthly cap/limit for the gateway |
| initial_order_count | Integer | Count of initial orders |
| declines_count | Integer | Count of declined orders |
| rebill_order_count | Integer | Count of subscription orders |
| gateway | Object | A JSON object for further gateway specific details |
| gateway_status | String | Status of gateway if its Active/Inactive/Gateway Decline Limit Met/Maxed Out. |

The payload for gateway from the previous table above is returned as a JSON object. The details of gateway is formatted like in the table below.

| Field | Data Type | Description |
| --- | --- | --- |
| account_id | string | The account ID of gateway |
| createdOn | String | The date when gateway profile was created |
| current_monthly_amount | Integer | This is the current amount for the month on the gateway. |
| id | Number | This is the ID of gateway profile |
| alias | Number | The Gateway Profile alias. |
| account_name | Number | The account alias |
| currency | Number | The Gateway Profile currency details |
| fields | Number | The Gateway Profile fields |

```php
function paymentRouterGateways(string $domain, string $v2Ext, string $paymentRouterId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `paymentRouterId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$paymentRouterId = 'payment_router_id8';

$paymentRouterController = $client->getPaymentRouterController();
$apiResponse = $paymentRouterController->paymentRouterGateways(
    $domain,
    $v2Ext,
    $paymentRouterId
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

