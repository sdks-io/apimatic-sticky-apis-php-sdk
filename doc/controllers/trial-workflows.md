# Trial Workflows

```php
$trialWorkflowsController = $client->getTrialWorkflowsController();
```

## Class Name

`TrialWorkflowsController`

## Methods

* [Get Trial Workflows](../../doc/controllers/trial-workflows.md#get-trial-workflows)
* [Get One Trial Workflow](../../doc/controllers/trial-workflows.md#get-one-trial-workflow)
* [Create Trial Workflow](../../doc/controllers/trial-workflows.md#create-trial-workflow)
* [Copy Trial Workflow](../../doc/controllers/trial-workflows.md#copy-trial-workflow)
* [Update Trial Workflow](../../doc/controllers/trial-workflows.md#update-trial-workflow)
* [Delete Trial Workflow](../../doc/controllers/trial-workflows.md#delete-trial-workflow)
* [Relate to Offer](../../doc/controllers/trial-workflows.md#relate-to-offer)
* [Relate Many to Offer](../../doc/controllers/trial-workflows.md#relate-many-to-offer)
* [Unrelate from Offer](../../doc/controllers/trial-workflows.md#unrelate-from-offer)


# Get Trial Workflows

Fetch a list of trial workflow objects.

**Response Data**\
Response parameters expected in each trial workflow object contained within the `data` field **array**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                               | Integer      | The trial workflow ID.                       |
| name                             | String       | The trial workflow name.                     |
| is_active                        | Integer Flag | The trial workflow active status.            |
| is_deleted                       | Integer Flag | The trial workflow deleted status.           |
| created_by                       | Integer      | The user ID that created the trial workflow. |
| updated_by                       | Integer      | The user ID that last updated the trial workflow. |
| created_at                       | String       | A timestamp that represents when the trial workflow was created. |
| updated_at                       | String       | A timestamp that represents when the trial workflow was last updated. |
| units                            | Array        | Array of trial workflow unit objects associated with this trial workflow. |
| units.\*.id                       | Integer      | The trial workflow unit ID. |
| units.\*.trial_workflow_id        | Integer      | The trial workflow ID associated with this trial workflow unit. |
| units.\*.step_number              | Integer      | The step number in which this trial workflow unit's configurations will be enforced. |
| units.\*.name                     | String       | The trial workflow unit name. |
| units.\*.duration                 | Integer      | The amount of days used to determine the next recurring date during this trial workflow unit's billing event. |
| units.\*.price                    | Float        | Custom line item price to be charged during this trial workflow unit's billing event. |
| units.\*.product_id               | Integer      | Custom product ID to be selected for purchase during this trial workflow unit's billing event. |
| units.\*.is_shippable             | Integer Flag | Specifies whether or not a line item will ship during this trial workflow unit's billing event. |
| units.\*.is_notifiable            | Integer Flag | Specifies whether or not an order confirmation email will get sent during this trial workflow unit's billing event. |
| units.\*.is_one_time_pairable     | Integer Flag | Specifies if one time paired products can be attached during this trial workflow unit's billing event. |
| units.\*.is_active                | Integer Flag | The trial workflow unit active status. |
| units.\*.is_deleted               | Integer Flag | The trial workflow unit deleted status. |
| units.\*.created_by               | Integer      | The user ID that created the trial workflow unit. |
| units.\*.updated_by               | Integer      | The user ID that last updated the trial workflow unit. |
| units.\*.created_at               | String       | A timestamp that represents when the trial workflow unit was created. |
| units.\*.updated_at               | String       | A timestamp that represents when the trial workflow unit was last updated. |
| units.\*.is_parent_cancellable    | Integer Flag | Specified whether or not to refund the parent order associated with this trial workflow unit's billing event. |
| units.\*.shipping_price_type_id   | Integer      | An identifier that tells the system how to determine the shipping charge on a specified trial workflow unit. See Get Shipping Price Type API for allowed values. |
| units.\*.shipping_price           | Float        | The custom shipping price to be used on this trial workflow unit.  Applicable when shipping_price_type_id is 4. |

```php
function getTrialWorkflows(string $domain, string $v2Ext): ApiResponse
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

$trialWorkflowsController = $client->getTrialWorkflowsController();
$apiResponse = $trialWorkflowsController->getTrialWorkflows(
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


# Get One Trial Workflow

Fetch a specific trial workflow object by ID.

**Response Data**\
Response parameters expected in the trial workflow object contained within the data field **object**:

| Field                                   | Data Type    | Description                            |
| --------------------------------------- | ------------ | -------------------------------------- |
| id                               | Integer      | The trial workflow ID.                       |
| name                             | String       | The trial workflow name.                     |
| is_active                        | Integer Flag | The trial workflow active status.            |
| is_deleted                       | Integer Flag | The trial workflow deleted status.           |
| created_by                       | Integer      | The user ID that created the trial workflow. |
| updated_by                       | Integer      | The user ID that last updated the trial workflow. |
| created_at                       | String       | A timestamp that represents when the trial workflow was created. |
| updated_at                       | String       | A timestamp that represents when the trial workflow was last updated. |
| units                            | Array        | Array of trial workflow unit objects associated with this trial workflow. |
| units.\*.id                       | Integer      | The trial workflow unit ID. |
| units.\*.trial_workflow_id        | Integer      | The trial workflow ID associated with this trial workflow unit. |
| units.\*.step_number              | Integer      | The step number in which this trial workflow unit's configurations will be enforced. |
| units.\*.name                     | String       | The trial workflow unit name. |
| units.\*.duration                 | Integer      | The amount of days used to determine the next recurring date during this trial workflow unit's billing event. |
| units.\*.price                    | Float        | Custom line item price to be charged during this trial workflow unit's billing event. |
| units.\*.product_id               | Integer      | Custom product ID to be selected for purchase during this trial workflow unit's billing event. |
| units.\*.is_shippable             | Integer Flag | Specifies whether or not a line item will ship during this trial workflow unit's billing event. |
| units.\*.is_notifiable            | Integer Flag | Specifies whether or not an order confirmation email will get sent during this trial workflow unit's billing event. |
| units.\*.is_one_time_pairable     | Integer Flag | Specifies if one time paired products can be attached during this trial workflow unit's billing event. |
| units.\*.is_active                | Integer Flag | The trial workflow unit active status. |
| units.\*.is_deleted               | Integer Flag | The trial workflow unit deleted status. |
| units.\*.created_by               | Integer      | The user ID that created the trial workflow unit. |
| units.\*.updated_by               | Integer      | The user ID that last updated the trial workflow unit. |
| units.\*.created_at               | String       | A timestamp that represents when the trial workflow unit was created. |
| units.\*.updated_at               | String       | A timestamp that represents when the trial workflow unit was last updated. |
| units.\*.is_parent_cancellable    | Integer Flag | Specified whether or not to refund the parent order associated with this trial workflow unit's billing event. |
| units.\*.shipping_price_type_id   | Integer      | An identifier that tells the system how to determine the shipping charge on a specified trial workflow unit. See Get Shipping Price Type API for allowed values. |
| units.\*.shipping_price           | Float        | The custom shipping price to be used on this trial workflow unit.  Applicable when shipping_price_type_id is 4. |

```php
function getOneTrialWorkflow(string $domain, string $v2Ext): ApiResponse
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

$trialWorkflowsController = $client->getTrialWorkflowsController();
$apiResponse = $trialWorkflowsController->getOneTrialWorkflow(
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


# Create Trial Workflow

Create a trial workflow.

**Request Data**\
Request parameters expected during this API call:

| Field                             | Requirement | Default | Data Type    | Description                            |
| --------------------------------- | -------- | --- | ------------ | -------------------------------------- |
| name                              | Required | - | String       | The trial workflow name.                     |
| is_active                         | Optional | 1 | Integer Flag | The trial workflow active status.            |
| units                             | Required | - | Array        | Array of trial workflow unit objects associated with this trial workflow. |
| units.\*.step_number              | Required | - | Integer      | The step number in which this trial workflow unit's configurations will be enforced. |
| units.\*.name                     | Required | - | String       | The trial workflow unit name. |
| units.\*.duration                 | Optional | `null` | Integer      | The amount of days used to determine the next recurring date during this trial workflow unit's billing event. |
| units.\*.price                    | Optional | `null` | Float        | Custom line item price to be charged during this trial workflow unit's billing event. |
| units.\*.product_id               | Optional | 1 | Integer      | Custom product ID to be selected for purchase during this trial workflow unit's billing event. |
| units.\*.is_shippable             | Optional | 1 | Integer Flag | Specifies whether or not a line item will ship during this trial workflow unit's billing event. |
| units.\*.is_notifiable            | Optional | 1 | Integer Flag | Specifies whether or not an order confirmation email will get sent during this trial workflow unit's billing event. |
| units.\*.is_one_time_pairable     | Optional | 1 | Integer Flag | Specifies if one time paired products can be attached during this trial workflow unit's billing event. |
| units.\*.is_parent_cancellable    | Optional | 0 | Integer Flag | Specified whether or not to refund the parent order associated with this trial workflow unit's billing event. |
| units.\*.shipping_price_type_id   | Optional | 1 | Integer      | An identifier that tells the system how to determine the shipping charge on a specified trial workflow unit. See Get Shipping Price Type API for allowed values. |
| units.\*.shipping_price           | Required Sometimes | `null` | Float        | The custom shipping price to be used on this trial workflow unit.  Applicable when shipping_price_type_id is 4. |

```php
function createTrialWorkflow(CreateTrialWorkflowRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`CreateTrialWorkflowRequest`](../../doc/models/create-trial-workflow-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = CreateTrialWorkflowRequestBuilder::init(
    'Basic Trial Workflow',
    1,
    [
        UnitBuilder::init(
            1,
            'Reservation Charge',
            2,
            2.5,
            0,
            0,
            0,
            0,
            4
        )
            ->productId(4)
            ->shippingPrice(0)
            ->build(),
        UnitBuilder::init(
            2,
            'Remaining Charge',
            28,
            17.5,
            1,
            1,
            1,
            1,
            2
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$trialWorkflowsController = $client->getTrialWorkflowsController();
$apiResponse = $trialWorkflowsController->createTrialWorkflow(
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


# Copy Trial Workflow

Copy a trial workflow.

```php
function copyTrialWorkflow(string $domain, string $v2Ext): ApiResponse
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

$trialWorkflowsController = $client->getTrialWorkflowsController();
$apiResponse = $trialWorkflowsController->copyTrialWorkflow(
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


# Update Trial Workflow

Update an existing trial workflow.

**Request Data**\
Request parameters expected during this API call:

| Field                             | Requirement | Default | Data Type    | Description                            |
| --------------------------------- | -------- | --- | ------------ | -------------------------------------- |
| replace                              | Optional | 0 | Integer Flag       | Specifies whether or not to append or replace trial workflow units passed in the `units` array.                     |
| name                              | Optional | - | String       | The trial workflow name.                     |
| is_active                         | Optional | 1 | Integer Flag | The trial workflow active status.            |
| units                             | Required | - | Array        | Array of trial workflow unit objects associated with this trial workflow. |
| units.\*.id              | Optional | - | Integer      | The trial workflow unit ID. Only specify this parameter when you want to update an existing trial workflow unit within the trial workflow. |
| units.\*.step_number              | Required Sometimes | - | Integer      | The step number in which this trial workflow unit's configurations will be enforced. Required when `id` is specified in a given trial workflow unit object. |
| units.\*.name                     | Required Sometimes | - | String       | The trial workflow unit name. Required when `id` is specified in a given trial workflow unit object. |
| units.\*.duration                 | Optional | `null` | Integer      | The amount of days used to determine the next recurring date during this trial workflow unit's billing event. |
| units.\*.price                    | Optional | `null` | Float        | Custom line item price to be charged during this trial workflow unit's billing event. |
| units.\*.product_id               | Optional | 1 | Integer      | Custom product ID to be selected for purchase during this trial workflow unit's billing event. |
| units.\*.is_shippable             | Optional | 1 | Integer Flag | Specifies whether or not a line item will ship during this trial workflow unit's billing event. |
| units.\*.is_notifiable            | Optional | 1 | Integer Flag | Specifies whether or not an order confirmation email will get sent during this trial workflow unit's billing event. |
| units.\*.is_one_time_pairable     | Optional | 1 | Integer Flag | Specifies if one time paired products can be attached during this trial workflow unit's billing event. |
| units.\*.is_parent_cancellable    | Optional | 0 | Integer Flag | Specified whether or not to refund the parent order associated with this trial workflow unit's billing event. |
| units.\*.shipping_price_type_id   | Optional | 1 | Integer      | An identifier that tells the system how to determine the shipping charge on a specified trial workflow unit. See Get Shipping Price Type API for allowed values. |
| units.\*.shipping_price           | Required Sometimes | `null` | Float        | The custom shipping price to be used on this trial workflow unit.  Applicable when shipping_price_type_id is 4. |

```php
function updateTrialWorkflow(UpdateTrialWorkflowRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateTrialWorkflowRequest`](../../doc/models/update-trial-workflow-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = UpdateTrialWorkflowRequestBuilder::init(
    'Advanced Trial Workflow',
    1,
    1,
    [
        UnitUpdateTrialWorkflowRequestBuilder::init(
            1,
            'Reservation Charge',
            2,
            2.75,
            0,
            0,
            0,
            0
        )
            ->productId(4)
            ->shippingPriceTypeId(4)
            ->shippingPrice(4.95)
            ->build(),
        UnitUpdateTrialWorkflowRequestBuilder::init(
            2,
            'Service Charge',
            18,
            10,
            1,
            0,
            0,
            0
        )
            ->shippingPriceTypeId(2)
            ->build(),
        UnitUpdateTrialWorkflowRequestBuilder::init(
            3,
            'Confirmation Charge',
            10,
            20,
            1,
            1,
            1,
            1
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$trialWorkflowsController = $client->getTrialWorkflowsController();
$apiResponse = $trialWorkflowsController->updateTrialWorkflow(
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


# Delete Trial Workflow

Delete an existing trial workflow.

```php
function deleteTrialWorkflow(string $domain, string $v2Ext): ApiResponse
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

$trialWorkflowsController = $client->getTrialWorkflowsController();
$apiResponse = $trialWorkflowsController->deleteTrialWorkflow(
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


# Relate to Offer

Associate a trial workflow to an offer.

**Request Data**

A request body is **not** required for this API call.  However, you can send the following request parameter(s):

| Field      | Requirement | Default | Data Type    | Description                            |
| ---------- | ----------- | ------- | ------------ | -------------------------------------- |
| is_default | Optional    | 0       | Integer Flag | Specifies whether or not the trial workflow associated with this request will be the default trial workflow for the offer associated with this request. |

```php
function relateToOffer(RelateToOfferRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RelateToOfferRequest`](../../doc/models/relate-to-offer-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = RelateToOfferRequestBuilder::init(
    1
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$trialWorkflowsController = $client->getTrialWorkflowsController();
$apiResponse = $trialWorkflowsController->relateToOffer(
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


# Relate Many to Offer

Associate 1 or more trial workflows to a single offer.

**Request Data**

Request parameters expected during this API call:

| Field             | Requirement | Default | Data Type    | Description                            |
| ----------------- | ----------- | ------- | ------------ | -------------------------------------- |
| ids               | Required    | -       | Array        | An array of objects specifying offers to associate. |
| ids.\*.id         | Required    | -       | Integer      | The offer ID that will relate to trial workflow associated with this API request. |
| ids.\*.is_default | Optional    | 0       | Integer Flag | Specifies whether or not the trial workflow associated with this request will be the default trial workflow for the offer associated with this request. |

```php
function relateManyToOffer(RelateManyToOfferRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RelateManyToOfferRequest`](../../doc/models/relate-many-to-offer-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```php
$body = RelateManyToOfferRequestBuilder::init(
    [
        IdBuilder::init(
            1,
            0
        )->build(),
        IdBuilder::init(
            2,
            1
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$trialWorkflowsController = $client->getTrialWorkflowsController();
$apiResponse = $trialWorkflowsController->relateManyToOffer(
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


# Unrelate from Offer

Break the association between a trial workflow and an existing offer.

```php
function unrelateFromOffer(string $domain, string $v2Ext): ApiResponse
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

$trialWorkflowsController = $client->getTrialWorkflowsController();
$apiResponse = $trialWorkflowsController->unrelateFromOffer(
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

