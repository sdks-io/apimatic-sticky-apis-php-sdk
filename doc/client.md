
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| timeout | `int` | Timeout for API calls in seconds.<br>*Default*: `0` |
| enableRetries | `bool` | Whether to enable retries and backoff feature.<br>*Default*: `false` |
| numberOfRetries | `int` | The number of retries to make.<br>*Default*: `0` |
| retryInterval | `float` | The retry time interval between the endpoint calls.<br>*Default*: `1` |
| backOffFactor | `float` | Exponential backoff factor to increase interval between retries.<br>*Default*: `2` |
| maximumRetryWaitTime | `int` | The maximum wait time in seconds for overall retrying requests.<br>*Default*: `0` |
| retryOnTimeout | `bool` | Whether to retry on request timeout.<br>*Default*: `true` |
| httpStatusCodesToRetry | `array` | Http status codes to retry against.<br>*Default*: `408, 413, 429, 500, 502, 503, 504, 521, 522, 524` |
| httpMethodsToRetry | `array` | Http methods to retry against.<br>*Default*: `'GET', 'PUT'` |
| loggingConfiguration | [`LoggingConfigurationBuilder`](../doc/logging-configuration-builder.md) | Represents the logging configurations for API calls |
| proxyConfiguration | [`ProxyConfigurationBuilder`](../doc/proxy-configuration-builder.md) | Represents the proxy configurations for API calls |
| basicCredentials | [`BasicCredentials`](auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |
| bearerCredentials | [`BearerCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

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

## sticky.io Restful API v2025.7.31 Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| getPermissionsController() | Gets PermissionsController |
| getAffiliatesController() | Gets AffiliatesController |
| getMetaController() | Gets MetaController |
| getBillingModelsController() | Gets BillingModelsController |
| getCampaignsController() | Gets CampaignsController |
| getAddressesController() | Gets AddressesController |
| getPaymentTypesMethodsController() | Gets PaymentTypesMethodsController |
| getWalletController() | Gets WalletController |
| getInterestsController() | Gets InterestsController |
| getCommunicationsController() | Gets CommunicationsController |
| getContactsController() | Gets ContactsController |
| getPromoCodesController() | Gets PromoCodesController |
| getCouponsController() | Gets CouponsController |
| getCustomFieldsController() | Gets CustomFieldsController |
| getCustomersController() | Gets CustomersController |
| getGatewaysController() | Gets GatewaysController |
| getImagesController() | Gets ImagesController |
| getTypesController() | Gets TypesController |
| getTemplatesController() | Gets TemplatesController |
| getNotesController() | Gets NotesController |
| getStartStopResetController() | Gets StartStopResetController |
| getProductsController() | Gets ProductsController |
| getDiscountController() | Gets DiscountController |
| getCreditsController() | Gets CreditsController |
| getOverridesController() | Gets OverridesController |
| getLineItemCustomOptionsController() | Gets LineItemCustomOptionsController |
| getLineItemManagementController() | Gets LineItemManagementController |
| getSubscriptionsController() | Gets SubscriptionsController |
| getOrdersController() | Gets OrdersController |
| getConfigurationsController() | Gets ConfigurationsController |
| getOffersController() | Gets OffersController |
| getAttributesController() | Gets AttributesController |
| getCategoriesController() | Gets CategoriesController |
| getVariantsController() | Gets VariantsController |
| getProspectsController() | Gets ProspectsController |
| getShippingController() | Gets ShippingController |
| getTokenizationController() | Gets TokenizationController |
| getUsersController() | Gets UsersController |
| getChargebackController() | Gets ChargebackController |
| getTrialWorkflowsController() | Gets TrialWorkflowsController |
| getInventoriesController() | Gets InventoriesController |
| getWarehouseController() | Gets WarehouseController |
| getOrderController() | Gets OrderController |
| getSubscriptionController() | Gets SubscriptionController |
| getPaymentRouterController() | Gets PaymentRouterController |
| getVolumeDiscountsController() | Gets VolumeDiscountsController |
| getMiscController() | Gets MiscController |

