# Overrides

```php
$overridesController = $client->getOverridesController();
```

## Class Name

`OverridesController`

## Methods

* [Create Subscription Override](../../doc/controllers/overrides.md#create-subscription-override)
* [Delete Subscription Override](../../doc/controllers/overrides.md#delete-subscription-override)
* [Update Subscription Override](../../doc/controllers/overrides.md#update-subscription-override)
* [Get Subscription Override](../../doc/controllers/overrides.md#get-subscription-override)
* [Set Subscription Address Override](../../doc/controllers/overrides.md#set-subscription-address-override)


# Create Subscription Override

This will create a subscription override when a specific product line item when passing the subscription id

```php
function createSubscriptionOverride(
    string $conten,
    CreateSubscriptionOverrideRequest $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `conten` | `string` | Header, Required | - |
| `body` | [`CreateSubscriptionOverrideRequest`](../../doc/models/create-subscription-override-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$conten = 'application/json';

$body = CreateSubscriptionOverrideRequestBuilder::init(
    1,
    1
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$overridesController = $client->getOverridesController();
$apiResponse = $overridesController->createSubscriptionOverride(
    $conten,
    $body,
    $domain,
    $v2Ext,
    $subscriptionId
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


# Delete Subscription Override

This is to delete a subscription override for a specific line item if a subscription id is passed.

```php
function deleteSubscriptionOverride(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$overridesController = $client->getOverridesController();
$apiResponse = $overridesController->deleteSubscriptionOverride(
    $domain,
    $v2Ext,
    $subscriptionId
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


# Update Subscription Override

This subscription override will have the capability of updating a specific line item via passing the subscription id.

```php
function updateSubscriptionOverride(
    UpdateSubscriptionOverrideRequest $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateSubscriptionOverrideRequest`](../../doc/models/update-subscription-override-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateSubscriptionOverrideRequestBuilder::init(
    2
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$overridesController = $client->getOverridesController();
$apiResponse = $overridesController->updateSubscriptionOverride(
    $body,
    $domain,
    $v2Ext,
    $subscriptionId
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


# Get Subscription Override

This route allows the user to see the subscription override for a specific line item when the subscription_id is passed.

```php
function getSubscriptionOverride(string $domain, string $v2Ext, string $subscriptionId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$overridesController = $client->getOverridesController();
$apiResponse = $overridesController->getSubscriptionOverride(
    $domain,
    $v2Ext,
    $subscriptionId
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


# Set Subscription Address Override

This is an idempotent operation that will set (create or update) the 'Address Override' for the subscription in question.

If the given address already exists in the system, the existing record will be referenced, otherwise it will be created.

```php
function setSubscriptionAddressOverride(
    SetSubscriptionAddressOverrideRequest $body,
    string $domain,
    string $v2Ext,
    string $subscriptionId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SetSubscriptionAddressOverrideRequest`](../../doc/models/set-subscription-address-override-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `subscriptionId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = SetSubscriptionAddressOverrideRequestBuilder::init(
    '560 W. Main',
    'Chicago',
    'IL',
    12345,
    'US'
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$subscriptionId = 'subscription_id0';

$overridesController = $client->getOverridesController();
$apiResponse = $overridesController->setSubscriptionAddressOverride(
    $body,
    $domain,
    $v2Ext,
    $subscriptionId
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

