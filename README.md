
# Getting Started with sticky.io Restful API v2025.7.31

## Introduction

sticky.io Restful API offers some new functionality as well as fully restful routes. All request with a payload should be sent as JSON. The authorization used is [Basic Authentication](https://swagger.io/docs/specification/authentication/basic-authentication/)

[Version 1 JSON API](https://developer-prod.sticky.io)

**Requests**

API requests that call for a request body are expected to be in **JSON Format**.

**Responses**

The v2 standard JSON responses will usually contain at least the following:

| Field | Data Type | Description |
| --- | --- | --- |
| status | String | Status of the API call. "SUCCESS" or "FAILURE" are possible values. |
| data | Mixed | Data returned by API call. It could be an object or an array of objects. |

**List Responses**

GET requests that return a list of entities will usually contain the following:

| Field | Data Type | Description |
| --- | --- | --- |
| status | String | Status of the API call. "SUCCESS" or "FAILURE" are possible values. |
| data | Mixed | Data returned by API call. It could be an object or an array of objects. |
| current_page | Integer | Current page associated with the dataset returned in `data`. |
| first_page_url | String | URL that maps to the first paginated list of a given entity. |
| last_page | Integer | Number of pages in a given dataset. |
| last_page_url | String | URL that maps to the last paginated list of a given entity. |
| next_page_url | String | URL that maps to the next paginated list of a given entity. |
| path | String | URL that maps to the index page of a given entity. |
| per_page | Mixed | Data returned by API call. It could be an object or an array of objects. |
| prev_page_url | Mixed | Data returned by API call. It could be an object or an array of objects. |
| from | Integer | Offset record number lower bound. |
| to | Mixed | Offset record number upper bound. |
| total | Integer | Total amount of records that exist for a given entity. |

## Install the Package

Run the following command to install the package and automatically add the dependency to your composer.json file:

```bash
composer require "sdksio/apimatic-sticky-apis-sdk:0.0.1"
```

Or add it to the composer.json file manually as given below:

```json
"require": {
    "sdksio/apimatic-sticky-apis-sdk": "0.0.1"
}
```

You can also view the package at:
https://packagist.org/packages/sdksio/apimatic-sticky-apis-sdk#0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `0` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| basicCredentials | [`BasicCredentials`](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |
| bearerCredentials | [`BearerCredentials`](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```php
use StickyIoRestfulApiV2025731Lib\Logging\LoggingConfigurationBuilder;
use StickyIoRestfulApiV2025731Lib\Logging\RequestLoggingConfigurationBuilder;
use StickyIoRestfulApiV2025731Lib\Logging\ResponseLoggingConfigurationBuilder;
use Psr\Log\LogLevel;
use StickyIoRestfulApiV2025731Lib\Environment;
use StickyIoRestfulApiV2025731Lib\Authentication\BasicCredentialsBuilder;
use StickyIoRestfulApiV2025731Lib\Authentication\BearerCredentialsBuilder;
use StickyIoRestfulApiV2025731Lib\StickyIoRestfulApiV2025731ClientBuilder;

$client = StickyIoRestfulApiV2025731ClientBuilder::init()
    ->basicCredentials(
        BasicCredentialsBuilder::init(
            'username',
            'password'
        )
    )
    ->bearerCredentials(
        BearerCredentialsBuilder::init(
            'AccessToken'
        )
    )
    ->environment(Environment::PRODUCTION)
    ->loggingConfiguration(
        LoggingConfigurationBuilder::init()
            ->level(LogLevel::INFO)
            ->requestConfiguration(RequestLoggingConfigurationBuilder::init()->body(true))
            ->responseConfiguration(ResponseLoggingConfigurationBuilder::init()->headers(true))
    )
    ->build();
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`basic (Basic Authentication)`](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/auth/basic-authentication.md)
* [`bearer (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Billing Models](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/billing-models.md)
* [Campaigns](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/campaigns.md)
* [Payment Types Methods](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/payment-types-methods.md)
* [Promo Codes](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/promo-codes.md)
* [Custom Fields](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/custom-fields.md)
* [Start Stop Reset](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/start-stop-reset.md)
* [Line Item Custom Options](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/line-item-custom-options.md)
* [Line Item Management](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/line-item-management.md)
* [Trial Workflows](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/trial-workflows.md)
* [Payment Router](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/payment-router.md)
* [Volume Discounts](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/volume-discounts.md)
* [Permissions](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/permissions.md)
* [Affiliates](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/affiliates.md)
* [Meta](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/meta.md)
* [Addresses](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/addresses.md)
* [Wallet](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/wallet.md)
* [Interests](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/interests.md)
* [Communications](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/communications.md)
* [Contacts](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/contacts.md)
* [Coupons](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/coupons.md)
* [Customers](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/customers.md)
* [Gateways](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/gateways.md)
* [Images](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/images.md)
* [Types](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/types.md)
* [Templates](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/templates.md)
* [Notes](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/notes.md)
* [Products](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/products.md)
* [Discount](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/discount.md)
* [Credits](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/credits.md)
* [Overrides](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/overrides.md)
* [Subscriptions](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/subscriptions.md)
* [Orders](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/orders.md)
* [Configurations](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/configurations.md)
* [Offers](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/offers.md)
* [Attributes](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/attributes.md)
* [Categories](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/categories.md)
* [Variants](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/variants.md)
* [Prospects](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/prospects.md)
* [Shipping](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/shipping.md)
* [Tokenization](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/tokenization.md)
* [Users](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/users.md)
* [Chargeback](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/chargeback.md)
* [Inventories](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/inventories.md)
* [Warehouse](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/warehouse.md)
* [Order](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/order.md)
* [Subscription](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/subscription.md)
* [Misc](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/controllers/misc.md)

## SDK Infrastructure

### Configuration

* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)
* [LoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/logging-configuration-builder.md)
* [RequestLoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/request-logging-configuration-builder.md)
* [ResponseLoggingConfigurationBuilder](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/response-logging-configuration-builder.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [FileWrapper](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/file-wrapper.md)
* [ApiResponse](https://www.github.com/sdks-io/apimatic-sticky-apis-php-sdk/tree/0.0.1/doc/api-response.md)

