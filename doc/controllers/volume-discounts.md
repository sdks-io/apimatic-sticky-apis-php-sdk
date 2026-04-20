# Volume Discounts

```php
$volumeDiscountsController = $client->getVolumeDiscountsController();
```

## Class Name

`VolumeDiscountsController`

## Methods

* [Get Volume Discounts](../../doc/controllers/volume-discounts.md#get-volume-discounts)
* [Get Volume Discount](../../doc/controllers/volume-discounts.md#get-volume-discount)
* [Add Volume Discount](../../doc/controllers/volume-discounts.md#add-volume-discount)
* [Copy Volume Discount](../../doc/controllers/volume-discounts.md#copy-volume-discount)
* [Relate the Campaign in Volume Discount](../../doc/controllers/volume-discounts.md#relate-the-campaign-in-volume-discount)
* [Unrelate the Campaign in Volume Discount](../../doc/controllers/volume-discounts.md#unrelate-the-campaign-in-volume-discount)
* [Update Volume Discount](../../doc/controllers/volume-discounts.md#update-volume-discount)
* [Delete Volume Discount](../../doc/controllers/volume-discounts.md#delete-volume-discount)


# Get Volume Discounts

Fetch a list of volume discount objects.

**Response Data**  
Response parameters expected in each volume discount object contained within the `data` field **array**:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The volume discount ID. |
| name | String | The volume discount name |
| description | String | The volume discount description |
| is_active | Integer Flag | The volume discount active status. |
| created_at | String | The volume discount creation timestamp. |
| updated_at | String | The volume discount updation timestamp. |
| created_by | Integer | The admin user ID that created the volume discount. |
| updated_by | Integer | The admin user ID that last updated the volume discount. |
| is_exclude_non_recurring | Integer Flag | Flag that determines whether or not the volume discount is active for non recurring products. |
| apply_to_type_id | Integer Flag | Flag that determines whether initial or recurring or it will apply for both.  <br>1 = Initial  <br>2 = Recurring  <br>3 = Both |
| quantities | Array | Array of quantity rule object associated with the volume discount. |
| quantities.\*.id | Integer | The quantity rule ID associated with the volume discount profile. |
| quantities.\*.volume_discount_id | Integer | The volume discount ID associated with the quantity rule. |
| quantities.\*.lower_bound | Integer | The minimum quantity value of the quantity rule that is required to apply the volume discount. |
| quantities.\*.upper_bound | Integer | The maximum quantity value of the quantity rule that is required to apply the volume discount. |
| quantities.\*.discount_type_id | Integer | Flag that determines whether percent or dollar.  <br>1 = percent  <br>2 = dollar |
| quantities.\*.amount | Numeric | This is the discount value which can be either PERCENT or DOLLAR depending on the discount type. |
| quantities.\*.created_at | String | The quantity rules profile creation timestamp. |
| quantities.\*.updated_at | String | The quantity rules profile updation timestamp. |
| products | Array | Array of product id's associated with the volume discount. |
| campaigns | Array | Array of campaign object associated with the volume discount profile. |
| campaigns.\*.id | Integer | The campaign ID |
| campaigns.\*.name | String | The campaign name |

```php
function getVolumeDiscounts(string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetVolumeDiscounts`](../../doc/models/get-volume-discounts.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$volumeDiscountsController = $client->getVolumeDiscountsController();
$apiResponse = $volumeDiscountsController->getVolumeDiscounts(
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetVolumeDiscounts:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```


# Get Volume Discount

Fetch a single volume discount object.

**Response Data  
**Response parameters contained within the data field object:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The volume discount ID. |
| name | String | The volume discount name |
| description | String | The volume discount description |
| is_active | Integer Flag | The volume discount active status. |
| created_at | String | The volume discount creation timestamp. |
| updated_at | String | The volume discount updation timestamp. |
| created_by | Integer | The admin user ID that created the volume discount. |
| updated_by | Integer | The admin user ID that last updated the volume discount. |
| is_exclude_non_recurring | Integer Flag | Flag that determines whether or not the volume discount is active for non recurring products. |
| apply_to_type_id | Integer Flag | Flag that determines whether initial or recurring or it will apply for both.  <br>1 = Initial  <br>2 = Recurring  <br>3 = Both |
| quantities | Array | Array of quantity rule object associated with the volume discount. |
| quantities.\*.id | Integer | The quantity rule ID associated with the volume discount profile. |
| quantities.\*.volume_discount_id | Integer | The volume discount ID associated with the quantity rule. |
| quantities.\*.lower_bound | Integer | The minimum quantity value of the quantity rule that is required to apply the volume discount. |
| quantities.\*.upper_bound | Integer | The maximum quantity value of the quantity rule that is required to apply the volume discount. |
| quantities.\*.discount_type_id | Integer | Flag that determines whether percent or dollar.  <br>1 = percent  <br>2 = dollar |
| quantities.\*.amount | Numeric | This is the discount value which can be either PERCENT or DOLLAR depending on the discount type. |
| quantities.\*.created_at | String | The quantity rules profile creation timestamp. |
| quantities.\*.updated_at | String | The quantity rules profile updation timestamp. |
| products | Array | Array of product id's associated with the volume discount. |
| campaigns | Array | Array of campaign object associated with the volume discount profile. |
| campaigns.\*.id | Integer | The campaign ID |
| campaigns.\*.name | String | The campaign name |

```php
function getVolumeDiscount(string $domain, string $v2Ext, string $volumeDiscountId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `volumeDiscountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`GetVolumeDiscount`](../../doc/models/get-volume-discount.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$volumeDiscountId = 'volume_discount_id4';

$volumeDiscountsController = $client->getVolumeDiscountsController();
$apiResponse = $volumeDiscountsController->getVolumeDiscount(
    $domain,
    $v2Ext,
    $volumeDiscountId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'GetVolumeDiscount:';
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
    "id": 1,
    "name": "Becca Volume Discount",
    "description": "Becks Test Volume Discount Description",
    "is_active": 1,
    "created_at": "2021-08-02T15:50:29.000000Z",
    "updated_at": "2023-03-02T23:35:52.000000Z",
    "created_by": 1000035,
    "updated_by": 1,
    "is_exclude_non_recurring": 1,
    "apply_to_type_id": 2,
    "quantities": [
      {
        "id": 754,
        "volume_discount_id": 1,
        "lower_bound": 6,
        "upper_bound": 10,
        "discount_type_id": 1,
        "amount": "20.00",
        "created_at": "2023-08-16T21:17:22.000000Z",
        "updated_at": "2023-08-16T21:17:22.000000Z"
      },
      {
        "id": 755,
        "volume_discount_id": 1,
        "lower_bound": 11,
        "upper_bound": 15,
        "discount_type_id": 1,
        "amount": "40.00",
        "created_at": "2023-08-16T21:17:22.000000Z",
        "updated_at": "2023-08-16T21:17:22.000000Z"
      },
      {
        "id": 756,
        "volume_discount_id": 1,
        "lower_bound": 16,
        "upper_bound": 45,
        "discount_type_id": 1,
        "amount": "50.00",
        "created_at": "2023-08-16T21:17:22.000000Z",
        "updated_at": "2023-08-16T21:17:22.000000Z"
      }
    ],
    "products": [
      4,
      855,
      947,
      863,
      862,
      852,
      884,
      951,
      953
    ],
    "campaigns": [
      {
        "id": 8,
        "name": "second reg campaign"
      },
      {
        "id": 9,
        "name": "Pat_BMCampaign"
      },
      {
        "id": 10,
        "name": "Per item campaign"
      },
      {
        "id": 12,
        "name": "Pat_BMBxC"
      },
      {
        "id": 13,
        "name": "Loyalty campaign"
      },
      {
        "id": 15,
        "name": "Pat_Scn1"
      },
      {
        "id": 16,
        "name": "Pat_Scn2"
      },
      {
        "id": 17,
        "name": "Ticket test campaign"
      },
      {
        "id": 18,
        "name": "bundles test campaigns"
      },
      {
        "id": 19,
        "name": "Mp tax test"
      },
      {
        "id": 20,
        "name": "Pat_PreBuiltBundleCamp"
      },
      {
        "id": 21,
        "name": "Pat_CustomBundleCamp"
      },
      {
        "id": 25,
        "name": "Pat_CustomBundleCamp_558_a"
      },
      {
        "id": 26,
        "name": "Pat_CustomBundleCamp_558_b"
      },
      {
        "id": 27,
        "name": "First pre paid campaign"
      },
      {
        "id": 28,
        "name": "Pat_PrePaid_Campaign"
      },
      {
        "id": 29,
        "name": "Tristin Updated name"
      },
      {
        "id": 30,
        "name": "Trial ticket campaign"
      },
      {
        "id": 31,
        "name": "Pat_Prepaid5.60"
      },
      {
        "id": 33,
        "name": "Marvin Test Campaign (No Touchie!)"
      },
      {
        "id": 34,
        "name": "Pat_StraightSaleCamp"
      },
      {
        "id": 35,
        "name": "Pat_BasicOfferCamp_IC"
      },
      {
        "id": 36,
        "name": "Blueberry Hair "
      },
      {
        "id": 37,
        "name": "ZenBox Campaign"
      },
      {
        "id": 38,
        "name": "Pat_PrepaidOffers"
      },
      {
        "id": 39,
        "name": "Regression 5.61 campaign "
      },
      {
        "id": 40,
        "name": "5.61 campaign no tocar"
      },
      {
        "id": 41,
        "name": "Pat_ShipHotfix"
      },
      {
        "id": 42,
        "name": "MGF Test Campaign"
      },
      {
        "id": 43,
        "name": "LimeLight Coffee (DO NOT TOUCH)"
      },
      {
        "id": 44,
        "name": "quick campaign test"
      },
      {
        "id": 45,
        "name": "Pat_BasicOfferCamp_PaymentRouting"
      },
      {
        "id": 46,
        "name": "Gift campaing"
      },
      {
        "id": 47,
        "name": "Pat_PaypalCampaign"
      },
      {
        "id": 48,
        "name": "Pat_RechargeCampaign"
      },
      {
        "id": 50,
        "name": "Pat_RechargeCampaign_Single"
      },
      {
        "id": 51,
        "name": "Pat_RGR562"
      },
      {
        "id": 52,
        "name": "lift logic campaign lg test"
      },
      {
        "id": 53,
        "name": "Regression 5.62 campaign"
      },
      {
        "id": 54,
        "name": "LiftLogic test campaign"
      },
      {
        "id": 55,
        "name": "Pat_DiscountIssue"
      },
      {
        "id": 56,
        "name": "trial test campaign"
      },
      {
        "id": 57,
        "name": "Cat offers"
      },
      {
        "id": 58,
        "name": "second trial campaign"
      },
      {
        "id": 59,
        "name": "Pat_CustomCampaign"
      },
      {
        "id": 60,
        "name": "Pat_CombineAddressON"
      },
      {
        "id": 61,
        "name": "LG Campaign Test Offer"
      },
      {
        "id": 62,
        "name": "Pat_CaptureHOTFIX"
      },
      {
        "id": 63,
        "name": "LG Recur ticket test"
      },
      {
        "id": 64,
        "name": "Pat_CombineOFFShipworksCustomBundle"
      },
      {
        "id": 65,
        "name": "Pat_SingleProdCamp"
      },
      {
        "id": 66,
        "name": "prepaid test campaign"
      },
      {
        "id": 67,
        "name": "LG combined shipment campaign"
      },
      {
        "id": 68,
        "name": "LG combined shipment campaign (COPY)"
      },
      {
        "id": 69,
        "name": "regression 5.63 campaign"
      },
      {
        "id": 71,
        "name": "PSiGate 3D Verify Test USD"
      },
      {
        "id": 72,
        "name": "Pat_MarHOTFIX"
      },
      {
        "id": 73,
        "name": "Regression 5.64 campaign"
      },
      {
        "id": 74,
        "name": "LG Regression Campaign 5.64"
      },
      {
        "id": 75,
        "name": "Pat_Prepaid564"
      },
      {
        "id": 77,
        "name": "LG offer buga test"
      },
      {
        "id": 78,
        "name": "Pat_DeleteBundleChild"
      },
      {
        "id": 79,
        "name": "Pat_Prepaid&StandardOffers"
      },
      {
        "id": 82,
        "name": "LG campaign test nutra 5.63"
      },
      {
        "id": 83,
        "name": "Pat_Standard30days"
      },
      {
        "id": 84,
        "name": "Pat_Standard"
      },
      {
        "id": 85,
        "name": "Pat_Prepaid"
      },
      {
        "id": 86,
        "name": "Pat_Prepaid2"
      },
      {
        "id": 88,
        "name": "Pat_StraightPrepaid"
      },
      {
        "id": 89,
        "name": "Campaign edigital - FL"
      },
      {
        "id": 90,
        "name": "Pat_566"
      },
      {
        "id": 91,
        "name": "Pat_566_Classic_CustomBundleFixedNoTrial"
      },
      {
        "id": 93,
        "name": "Pat_566Campaign"
      },
      {
        "id": 94,
        "name": "Pat_566Campaign_CustomPricing"
      },
      {
        "id": 95,
        "name": "LiftLogic campaign"
      },
      {
        "id": 96,
        "name": "Pat_BillBySchedule"
      },
      {
        "id": 98,
        "name": "Pat_CampAllBM"
      },
      {
        "id": 99,
        "name": "Liftlogic campaign test - FL"
      },
      {
        "id": 100,
        "name": "Pat_CouponCamp"
      },
      {
        "id": 101,
        "name": "Pat_NMI_Campaign_CaptureON"
      },
      {
        "id": 102,
        "name": "Pat_CampAllBM_PROn"
      },
      {
        "id": 103,
        "name": "Pat_CampAllBM_PROn- Test Issue"
      },
      {
        "id": 104,
        "name": "Boltpay campaign"
      },
      {
        "id": 105,
        "name": "boltpay check campaign"
      },
      {
        "id": 106,
        "name": "iutyfsjtdzhrse"
      },
      {
        "id": 107,
        "name": "MP Campaign"
      },
      {
        "id": 108,
        "name": "Matt_TestCampaign"
      },
      {
        "id": 109,
        "name": "Pat_Camp568"
      },
      {
        "id": 111,
        "name": "Pat_PairedProdCamp"
      },
      {
        "id": 112,
        "name": "Pat_ALLBUNDLESCamp"
      },
      {
        "id": 114,
        "name": "PAT_CAMPAIGN569"
      },
      {
        "id": 115,
        "name": "liftlogic appkey test -  FL"
      },
      {
        "id": 116,
        "name": "PAT_CAMPAIGN570"
      },
      {
        "id": 118,
        "name": "Pat_NMI_Campaign_CombineON_570"
      },
      {
        "id": 119,
        "name": "PAT_RGRCAMP570"
      },
      {
        "id": 120,
        "name": "PAT-MailNotif"
      },
      {
        "id": 121,
        "name": "PAT-STD (COPY)"
      },
      {
        "id": 122,
        "name": "API JSON PR"
      },
      {
        "id": 123,
        "name": "Matt_Regression_5.71"
      },
      {
        "id": 124,
        "name": "WP campaing"
      },
      {
        "id": 125,
        "name": "PAT-CAMP572"
      },
      {
        "id": 126,
        "name": "Amazon Pay campaign"
      },
      {
        "id": 127,
        "name": "Wade Delayed Billing"
      },
      {
        "id": 128,
        "name": "PAT-CAMP573"
      },
      {
        "id": 129,
        "name": "Matt-5.73Regression"
      },
      {
        "id": 130,
        "name": "PAT-3PLCAMP"
      },
      {
        "id": 132,
        "name": "PAT-CAMP574"
      },
      {
        "id": 133,
        "name": "CApture On shipment track num campaign"
      },
      {
        "id": 134,
        "name": "second capture on ship campaign"
      },
      {
        "id": 135,
        "name": "PAT-CAMP575"
      },
      {
        "id": 136,
        "name": "Seasonal Monthly Oils"
      },
      {
        "id": 137,
        "name": "MATTS CAMPAIGN DO NOT TOUCH"
      },
      {
        "id": 138,
        "name": "PAT - MAIN REGRESSION CAMPAIGN (DONT EDIT)"
      },
      {
        "id": 139,
        "name": "LimeLight Coffee (AmazonPay Testing)"
      },
      {
        "id": 140,
        "name": "PAT - MAIN REGRESSION CAMPAIGN (DON'T EDIT) 3D enabled"
      },
      {
        "id": 141,
        "name": "Stripe Connect USD Test"
      },
      {
        "id": 142,
        "name": "General Test Campaign (DO NOT TOUCH) "
      },
      {
        "id": 143,
        "name": "PAT-CAMP576"
      },
      {
        "id": 144,
        "name": "Stripe connect vale test campaign"
      },
      {
        "id": 145,
        "name": "Matt-7.0PostbackTest"
      },
      {
        "id": 147,
        "name": "LimeLight Coffee (Ros CoffeeKrush.com)"
      },
      {
        "id": 148,
        "name": "LimeLight Coffee (Ro's KoffeeCrush.com)"
      },
      {
        "id": 149,
        "name": "PAT-CAMP7.0"
      },
      {
        "id": 150,
        "name": "iCanPay campaign"
      },
      {
        "id": 151,
        "name": "LimeBeans All-Purpose Testing (Gavin)"
      },
      {
        "id": 152,
        "name": "Gavin Testing BM Tings"
      },
      {
        "id": 153,
        "name": "PAT-CAMP7.1"
      },
      {
        "id": 154,
        "name": "Liftlogic test campaign"
      },
      {
        "id": 155,
        "name": "Stacie Funnel Campaign"
      },
      {
        "id": 156,
        "name": "Pat- Camp7.2"
      },
      {
        "id": 157,
        "name": "iCan pay test campaign"
      },
      {
        "id": 158,
        "name": "Pat-Camp7.3"
      },
      {
        "id": 159,
        "name": "Gavstar"
      },
      {
        "id": 160,
        "name": "Restful 3pl campaign"
      },
      {
        "id": 161,
        "name": "Pat-Camp7.4"
      },
      {
        "id": 162,
        "name": "notifications test campaign"
      },
      {
        "id": 163,
        "name": "paypal braintree campaign"
      },
      {
        "id": 164,
        "name": "PAT-CAMP75"
      },
      {
        "id": 165,
        "name": "Fluidpay test campaign"
      },
      {
        "id": 166,
        "name": "CeptCampaignApiTest20"
      },
      {
        "id": 167,
        "name": "CeptCampaignApiTest20"
      },
      {
        "id": 168,
        "name": "CeptCampaignApiTest20"
      },
      {
        "id": 169,
        "name": "Vantiv campaign"
      },
      {
        "id": 170,
        "name": "MP - Vantiv"
      },
      {
        "id": 171,
        "name": "MP - RealDefense"
      },
      {
        "id": 172,
        "name": "Fibonatix Tests"
      },
      {
        "id": 173,
        "name": "step num test campaign"
      },
      {
        "id": 175,
        "name": "Log Prod Summary"
      },
      {
        "id": 176,
        "name": "Matt_7.6 Regression"
      },
      {
        "id": 179,
        "name": "sfasda"
      },
      {
        "id": 180,
        "name": "PAT-CAMP77"
      },
      {
        "id": 181,
        "name": "consent campaign"
      },
      {
        "id": 182,
        "name": "prepaid test campaign"
      },
      {
        "id": 183,
        "name": "ebanx test campaign"
      },
      {
        "id": 184,
        "name": "Keto Boost Campaign - FlexPay"
      },
      {
        "id": 185,
        "name": "Keto Boost Campaign - Gateway Simulator"
      },
      {
        "id": 186,
        "name": "NMI Paysafe - Keto Boost"
      },
      {
        "id": 187,
        "name": "Offers / BMs Campaign"
      },
      {
        "id": 188,
        "name": "avalara test campaign"
      },
      {
        "id": 189,
        "name": "Prepaid 29.95 campaign"
      },
      {
        "id": 190,
        "name": "EWL test campaign"
      },
      {
        "id": 191,
        "name": "FTP test campaign"
      },
      {
        "id": 192,
        "name": "FTPS test campaign "
      },
      {
        "id": 193,
        "name": "SFTP test campaign"
      },
      {
        "id": 194,
        "name": "02 SFTP test campaign"
      },
      {
        "id": 195,
        "name": "Infocu5 test campaign"
      },
      {
        "id": 197,
        "name": "benchmark campaign"
      },
      {
        "id": 199,
        "name": "paypal discount "
      },
      {
        "id": 200,
        "name": "Gummy Worm Campaign - NMI Paysafe"
      },
      {
        "id": 202,
        "name": "ZIri test - FL"
      },
      {
        "id": 203,
        "name": "GoCardless GBP"
      },
      {
        "id": 204,
        "name": "PLK Trial campaign"
      },
      {
        "id": 205,
        "name": "EUR Campaign"
      },
      {
        "id": 206,
        "name": "Trev PLK"
      },
      {
        "id": 207,
        "name": "InvestorsAlley Marketing Campaign"
      },
      {
        "id": 208,
        "name": "paypal decline campaign"
      },
      {
        "id": 209,
        "name": "Ebanx testing  - FL"
      },
      {
        "id": 210,
        "name": "prepaid recurring campaign"
      },
      {
        "id": 211,
        "name": "Gavin's Chocolate Affiliate Campaign"
      },
      {
        "id": 212,
        "name": "Stripe Regression   - FL"
      },
      {
        "id": 213,
        "name": "Test hotfix payment types - FL"
      },
      {
        "id": 214,
        "name": "flexpay campaign"
      },
      {
        "id": 215,
        "name": "bin blocking campaign"
      },
      {
        "id": 216,
        "name": "force gw campaing"
      },
      {
        "id": 217,
        "name": "3 Pl 2.0 campaign"
      },
      {
        "id": 218,
        "name": "Shipbob test W/O CSA - FL"
      },
      {
        "id": 219,
        "name": "dm prepaid campaign"
      },
      {
        "id": 220,
        "name": "REGRESSION CAMPAIGN (DONT EDIT) (KRW)"
      },
      {
        "id": 221,
        "name": "REGRESSION CAMPAIGN (DON'T EDIT) (AUD)"
      },
      {
        "id": 222,
        "name": "Pay certify test campaign - FL"
      },
      {
        "id": 223,
        "name": "REGRESSION CAMPAIGN (DONT EDIT) (PEN)"
      },
      {
        "id": 224,
        "name": "REGRESSION CAMPAIGN (DON'T EDIT) (NGN)"
      },
      {
        "id": 225,
        "name": "Shipbob test W/CSA - FL"
      },
      {
        "id": 226,
        "name": "TEst order throught prospect - FL "
      },
      {
        "id": 227,
        "name": "not hold campaign"
      },
      {
        "id": 228,
        "name": "greenbox campaign"
      },
      {
        "id": 229,
        "name": "Test Campaign Gopayment 3d - FL"
      },
      {
        "id": 230,
        "name": "Members test campaign"
      },
      {
        "id": 231,
        "name": "REGRESSION CAMPAIGN (DON'T EDIT) (COPY)"
      },
      {
        "id": 232,
        "name": "Test Campaign checkout- FL"
      },
      {
        "id": 233,
        "name": "expired campaign"
      },
      {
        "id": 234,
        "name": "REGRESSION CAMPAIGN (DON'T EDIT) (COPY)"
      },
      {
        "id": 235,
        "name": "offer multiple products campaign"
      },
      {
        "id": 236,
        "name": "Not renew prepaid offer campaign"
      },
      {
        "id": 239,
        "name": "Vantiv Wallet token test - FL"
      },
      {
        "id": 240,
        "name": "Stripe wallet token test - FL"
      },
      {
        "id": 241,
        "name": "Square wallet token test - FL"
      },
      {
        "id": 242,
        "name": "Maxpay AUD Currency test - FL"
      },
      {
        "id": 243,
        "name": "Paul and Gavings OPP Campaign"
      },
      {
        "id": 244,
        "name": "general campaign V"
      },
      {
        "id": 245,
        "name": "Test Manag Subs - FL"
      },
      {
        "id": 248,
        "name": "double tax test campaign"
      },
      {
        "id": 249,
        "name": "Gavin Coffee Clone Testing - WP Related"
      },
      {
        "id": 250,
        "name": "Coffee Clone Testing - WP Related"
      },
      {
        "id": 251,
        "name": "new WP campaign"
      },
      {
        "id": 255,
        "name": "Test Campaign combine- FL"
      },
      {
        "id": 256,
        "name": "Test Campaign combine 02- FL"
      },
      {
        "id": 257,
        "name": "Test Campaign combine 03- FL"
      },
      {
        "id": 258,
        "name": "AmexVisaDiscoverMastercardCampaign"
      },
      {
        "id": 259,
        "name": "Gavin CBD Test"
      },
      {
        "id": 260,
        "name": "Test campaign  order_view  - FL"
      },
      {
        "id": 261,
        "name": "Trev Camp 1"
      },
      {
        "id": 262,
        "name": "Trev Camp 2"
      },
      {
        "id": 263,
        "name": "Trev Camp 3"
      },
      {
        "id": 264,
        "name": "Test payscout campaign - FL"
      },
      {
        "id": 265,
        "name": "Test Retrycount issue - FL"
      },
      {
        "id": 266,
        "name": "Test paypal issue- FL"
      },
      {
        "id": 267,
        "name": "Test shipworks- FL"
      },
      {
        "id": 268,
        "name": "REGRESSION CAMPAIGN (DONT EDIT) (COPY)"
      },
      {
        "id": 269,
        "name": "TH shirt campaign"
      },
      {
        "id": 270,
        "name": "general campaign V (COPY)"
      },
      {
        "id": 271,
        "name": "Variants"
      },
      {
        "id": 272,
        "name": "Test Shipstation campaign FL"
      },
      {
        "id": 273,
        "name": "tristin bcc test"
      },
      {
        "id": 274,
        "name": "test manage page"
      },
      {
        "id": 275,
        "name": "Test Affirm campign - FL"
      },
      {
        "id": 277,
        "name": "Test forecast campign - FL"
      },
      {
        "id": 278,
        "name": "Test Stripe connect - FL"
      },
      {
        "id": 279,
        "name": "Adam & Gavins Koffee Krush"
      },
      {
        "id": 280,
        "name": "Test payment router not - FL"
      },
      {
        "id": 281,
        "name": "REGRESSION CAMPAIGN (DONT EDIT) (COPY) (COPY)"
      },
      {
        "id": 283,
        "name": "NMI Paysafe Campaign"
      },
      {
        "id": 284,
        "name": "Basic TEST Campaign"
      },
      {
        "id": 285,
        "name": "tris"
      },
      {
        "id": 286,
        "name": "Acquired 3d test - FL"
      },
      {
        "id": 287,
        "name": "Adyen test - FL"
      },
      {
        "id": 288,
        "name": "REGRESSION CAMPAIGN (DONT EDIT) (COPY)"
      },
      {
        "id": 289,
        "name": "Avalara test - FL"
      },
      {
        "id": 290,
        "name": "Name"
      },
      {
        "id": 291,
        "name": "Name5"
      },
      {
        "id": 292,
        "name": "Name5"
      },
      {
        "id": 294,
        "name": "Tristin Updated name"
      },
      {
        "id": 295,
        "name": "This is where your updated description goes1111"
      },
      {
        "id": 296,
        "name": "This is where your updated description goes1111"
      },
      {
        "id": 297,
        "name": "This is where your updated description goes1111"
      },
      {
        "id": 298,
        "name": "This is where your updated description goes1111"
      },
      {
        "id": 299,
        "name": "This is where your updated description goes1111"
      },
      {
        "id": 300,
        "name": "This is where your updated description goes1111"
      },
      {
        "id": 301,
        "name": "This is where your updated description goes1111"
      },
      {
        "id": 302,
        "name": "Name"
      },
      {
        "id": 303,
        "name": "Name"
      },
      {
        "id": 304,
        "name": "Name"
      },
      {
        "id": 305,
        "name": "Name"
      },
      {
        "id": 306,
        "name": "Name"
      },
      {
        "id": 307,
        "name": "Name"
      },
      {
        "id": 308,
        "name": "Name"
      },
      {
        "id": 309,
        "name": "Tristin"
      },
      {
        "id": 310,
        "name": "Tristin"
      },
      {
        "id": 311,
        "name": "Name"
      },
      {
        "id": 312,
        "name": "Name"
      },
      {
        "id": 313,
        "name": "Name"
      },
      {
        "id": 314,
        "name": "Name"
      },
      {
        "id": 317,
        "name": "Name"
      },
      {
        "id": 319,
        "name": "MM TEST CAMPAIGN STICKY.IO"
      },
      {
        "id": 320,
        "name": "MM TEST"
      },
      {
        "id": 321,
        "name": "MM TEST CAMPAIGN 1"
      },
      {
        "id": 338,
        "name": "MM E2E 3"
      },
      {
        "id": 340,
        "name": "MM REVIEW 2"
      },
      {
        "id": 343,
        "name": "test"
      },
      {
        "id": 344,
        "name": "Wade Test Add 0311"
      },
      {
        "id": 345,
        "name": "REGRESSION CAMPAIGN (DONT EDIT) (COPY)"
      },
      {
        "id": 347,
        "name": "Wade Test Checkout USD"
      },
      {
        "id": 369,
        "name": "Test stripe campaign - FL"
      },
      {
        "id": 370,
        "name": "tristin test"
      },
      {
        "id": 376,
        "name": "eMerchant campaign - FL"
      },
      {
        "id": 385,
        "name": "MM TEST"
      },
      {
        "id": 387,
        "name": "Test expired campaign - FL"
      },
      {
        "id": 389,
        "name": "Test preauth campaign - FL"
      },
      {
        "id": 396,
        "name": "Fulfillment Testing Generic"
      },
      {
        "id": 399,
        "name": "expensive vale campaign"
      },
      {
        "id": 400,
        "name": "Test NZD stripe - FL"
      },
      {
        "id": 405,
        "name": "ShipBob Fulfillment Campaign"
      },
      {
        "id": 406,
        "name": "P2P campaing test - FL"
      },
      {
        "id": 408,
        "name": "Test NZD paypal - FL"
      },
      {
        "id": 411,
        "name": "Orbital Campaign general - FL"
      },
      {
        "id": 412,
        "name": "eMerchantPay"
      },
      {
        "id": 416,
        "name": "Prospect Test Campaign  - FL"
      },
      {
        "id": 421,
        "name": "Test Green Campaign - FL"
      },
      {
        "id": 422,
        "name": "NEW BRAINTREE TEST DONT YOU DARE TO TOUCH"
      },
      {
        "id": 423,
        "name": "Koun test campaign - FL"
      },
      {
        "id": 424,
        "name": "Smile test campaign - FL"
      },
      {
        "id": 425,
        "name": "OSE Offer test campaign - FL"
      },
      {
        "id": 426,
        "name": "quickpay vale campaign"
      },
      {
        "id": 427,
        "name": "Tristin Hunt"
      },
      {
        "id": 428,
        "name": "Tristin Hunt."
      },
      {
        "id": 430,
        "name": "Adam Miller Square"
      },
      {
        "id": 432,
        "name": "Test Campaign SlackPay- FL"
      },
      {
        "id": 434,
        "name": "Store"
      },
      {
        "id": 438,
        "name": "Second vale campaign"
      },
      {
        "id": 439,
        "name": "Test Campaign decline - FL"
      },
      {
        "id": 440,
        "name": "CB911 Test Campaign - FL"
      },
      {
        "id": 441,
        "name": "Wade Paypal Payment"
      },
      {
        "id": 443,
        "name": "Skubana campaing Test - FL"
      },
      {
        "id": 445,
        "name": "Smile test campaign - FL (COPY)"
      },
      {
        "id": 446,
        "name": "new sticky 2.0 vale campaign"
      },
      {
        "id": 462,
        "name": "new sticky 2.0 vale campaign (COPY)"
      },
      {
        "id": 463,
        "name": "new sticky 2.0 vale campaign (COPY) (COPY)"
      },
      {
        "id": 466,
        "name": "new test"
      },
      {
        "id": 467,
        "name": "New Campaign FP"
      },
      {
        "id": 468,
        "name": "Sticky 2.0 test campaign (COPY)"
      },
      {
        "id": 469,
        "name": "Second vale campaign (COPY)"
      },
      {
        "id": 470,
        "name": "FP DEV134 1 Variant"
      },
      {
        "id": 471,
        "name": "new sticky 2.0 vale campaign (COPY) (COPY) (COPY) (COPY)"
      },
      {
        "id": 474,
        "name": "Second vale paypal avalara"
      },
      {
        "id": 475,
        "name": "VALE CAMPAIGN"
      },
      {
        "id": 476,
        "name": "FP DEV134 2nd Variant"
      },
      {
        "id": 477,
        "name": "Camaping testing PR - FL"
      },
      {
        "id": 478,
        "name": "2021 Campaign FP 134"
      },
      {
        "id": 479,
        "name": "Pauls Force Seperate Test"
      },
      {
        "id": 480,
        "name": "FTP campaign test  - FL"
      },
      {
        "id": 481,
        "name": "Kount NOCOF/NOWP campaign test  - FL"
      },
      {
        "id": 482,
        "name": "DEV-683 Test campaing - FL"
      },
      {
        "id": 483,
        "name": "Adyen campaign"
      },
      {
        "id": 485,
        "name": "Becks Campaign"
      },
      {
        "id": 486,
        "name": "Beccas Campaign"
      },
      {
        "id": 487,
        "name": "Beccas 429"
      },
      {
        "id": 488,
        "name": "Beccas Campaign 705"
      },
      {
        "id": 489,
        "name": "MATTS CAMPAIGN DO NOT TOUCH (COPY)"
      },
      {
        "id": 491,
        "name": "MM PLN Campaign"
      },
      {
        "id": 492,
        "name": "Beccas 709 Campaign"
      },
      {
        "id": 493,
        "name": "PPP campaign test - FL"
      },
      {
        "id": 494,
        "name": "Disney / Marvel / Nickelodeon / Anime"
      },
      {
        "id": 495,
        "name": "Wix test campaign - FL"
      },
      {
        "id": 497,
        "name": "vale EUR campaign"
      },
      {
        "id": 498,
        "name": "Yotpo test campaign  - FL"
      },
      {
        "id": 499,
        "name": "LEGACY_NOCOF_INHERIT test  - FL"
      },
      {
        "id": 500,
        "name": "02 LEGACY_NOCOF_INHERIT test  - FL"
      },
      {
        "id": 501,
        "name": "FIRST VALE CAMPAIGN"
      },
      {
        "id": 502,
        "name": "SECOND VALE CAMPAIGN"
      },
      {
        "id": 503,
        "name": "Ogone test campaign - FL"
      },
      {
        "id": 504,
        "name": "MGF CAMPAIGN"
      },
      {
        "id": 505,
        "name": "SafeCharge test campaign - FL"
      },
      {
        "id": 506,
        "name": "Tristin PR Campaign"
      },
      {
        "id": 507,
        "name": "Currency - JPY Testing Campaign"
      },
      {
        "id": 508,
        "name": "Klaviyo reg campaign - FL"
      },
      {
        "id": 509,
        "name": "CSA general test - FL"
      },
      {
        "id": 511,
        "name": "Campaign test Copy (all active) - FL"
      },
      {
        "id": 515,
        "name": "Campaign test Copy (all active) - FL (Copy)"
      },
      {
        "id": 516,
        "name": "PayON Test Campaign  - FL"
      },
      {
        "id": 517,
        "name": "Google Pay Test"
      },
      {
        "id": 518,
        "name": "FIRST VALE CAMPAIGN (COPY)"
      },
      {
        "id": 519,
        "name": "Vantiv campaign - FL"
      },
      {
        "id": 520,
        "name": "Computop testing campaign"
      },
      {
        "id": 521,
        "name": "FIRST VALE CAMPAIGN OT COMBINE"
      },
      {
        "id": 522,
        "name": "campaign 3D vale"
      },
      {
        "id": 523,
        "name": "ShipBob Fulfillment Campaign - FL"
      },
      {
        "id": 524,
        "name": "Computop testing campaign (COPY)"
      },
      {
        "id": 525,
        "name": "Dunning orders test - FL"
      },
      {
        "id": 526,
        "name": "Tristin Fresh Test Campaign"
      },
      {
        "id": 527,
        "name": "CSA campaign"
      },
      {
        "id": 528,
        "name": "MATTS CAMPAIGN DO NOT TOUCH (COPY)"
      },
      {
        "id": 529,
        "name": "Test perserve campaign - FL"
      },
      {
        "id": 530,
        "name": "Paypal payments test  - FL"
      },
      {
        "id": 531,
        "name": "MATTS CAMPAIGN DO NOT TOUCH (COPY)"
      },
      {
        "id": 532,
        "name": "Test NUTRA"
      },
      {
        "id": 534,
        "name": "FIRST VALE CAMPAIGN OT COMBINE (COPY)"
      },
      {
        "id": 535,
        "name": "Tristin ACI"
      },
      {
        "id": 536,
        "name": "FIRST VALE CAMPAIGN ACQUIRED"
      },
      {
        "id": 537,
        "name": "FIRST VALE CAMPAIGN avalara copy"
      },
      {
        "id": 538,
        "name": "DEV-901 Campaign"
      },
      {
        "id": 539,
        "name": "DEV-901 Campaign (Copy)"
      },
      {
        "id": 540,
        "name": "MGF CAMPAIGN (Copy)"
      },
      {
        "id": 541,
        "name": "02 SFTP test campaign  - Fulfillment Testing"
      },
      {
        "id": 542,
        "name": "3PL 1.0 campaign - FL"
      },
      {
        "id": 543,
        "name": "3PL 2.0 campaign - FL"
      },
      {
        "id": 544,
        "name": "ShipBob Fulfillment V Campaign"
      },
      {
        "id": 545,
        "name": "Test Campaign view"
      },
      {
        "id": 546,
        "name": "Disney / Marvel / Nickelodeon Campaign (Copy)"
      },
      {
        "id": 547,
        "name": "MGF CAMPAIGN - Delayed Capture"
      },
      {
        "id": 548,
        "name": "EUR test"
      },
      {
        "id": 551,
        "name": "tirsitn"
      },
      {
        "id": 552,
        "name": "EUR test (Copy) - Jose"
      },
      {
        "id": 553,
        "name": "New vale campaign square"
      },
      {
        "id": 554,
        "name": "3PL vale campaign"
      },
      {
        "id": 555,
        "name": "3PL vale campaign hour delay"
      },
      {
        "id": 556,
        "name": "tirsitn (Copy)"
      },
      {
        "id": 557,
        "name": "Javi Test"
      },
      {
        "id": 558,
        "name": "tax campaign"
      },
      {
        "id": 559,
        "name": "FIRST VALE CAMPAIGN PAYPAL"
      },
      {
        "id": 560,
        "name": "FIRST VALE CAMPAIGN avalara copy (Copy)"
      },
      {
        "id": 561,
        "name": "Applepay vale campaign"
      },
      {
        "id": 562,
        "name": "2021 Campaign FP 134 (Copy)"
      },
      {
        "id": 563,
        "name": "several providers vale campaign"
      },
      {
        "id": 564,
        "name": "MATTS CAMPAIGN DO NOT TOUCH (Copy)"
      },
      {
        "id": 565,
        "name": "Javier Ls Testing Campaign"
      },
      {
        "id": 566,
        "name": "Maintain Campaign general - FL (Copy)"
      },
      {
        "id": 567,
        "name": "Test fulfillment campaign - FL"
      },
      {
        "id": 569,
        "name": "Akanksha Order Test Campaign"
      },
      {
        "id": 570,
        "name": "Paul And Team Campaign Test"
      },
      {
        "id": 571,
        "name": "MM CAD"
      },
      {
        "id": 573,
        "name": "MATTS CAMPAIGN DO NOT TOUCH JPY"
      },
      {
        "id": 574,
        "name": "Martins test campaign"
      },
      {
        "id": 575,
        "name": "2638 - Fluid EUR"
      },
      {
        "id": 576,
        "name": "2638 - Fluid GBP"
      },
      {
        "id": 577,
        "name": "2638 - Fluid PPC EUR"
      },
      {
        "id": 578,
        "name": "2638 - Fluid PPC GBP"
      },
      {
        "id": 579,
        "name": "Jess Dry Run"
      },
      {
        "id": 581,
        "name": "vvk_campaign"
      },
      {
        "id": 582,
        "name": "REGRESSION CAMPAIGN (DONT EDIT) (KRW) (NEW)"
      },
      {
        "id": 583,
        "name": "Keerthi test Campaign"
      },
      {
        "id": 584,
        "name": "2696 - Fluid AUD"
      },
      {
        "id": 585,
        "name": "2696 - Fluid NZD"
      },
      {
        "id": 586,
        "name": "2696 - Fluid PPC AUD"
      },
      {
        "id": 587,
        "name": "2696 - Fluid PPC NZD"
      },
      {
        "id": 588,
        "name": "K test Campaign"
      },
      {
        "id": 589,
        "name": "Mvolpe test campaign"
      },
      {
        "id": 590,
        "name": "Mvolpe test campaign NMI"
      },
      {
        "id": 591,
        "name": "Test campaign 2818 NMI"
      },
      {
        "id": 592,
        "name": "2499 test PR campaign - FL"
      },
      {
        "id": 593,
        "name": "Test campaign 2888 NMI"
      },
      {
        "id": 594,
        "name": "Test Campaign Fede Apply type = 1 - FL"
      },
      {
        "id": 595,
        "name": "Test Campaign Fede Apply type = 2 - FL"
      },
      {
        "id": 596,
        "name": "Test Campaign Fede Apply type = 3 - FL"
      },
      {
        "id": 598,
        "name": "2499 test PR campaign - FL (Copy)"
      },
      {
        "id": 599,
        "name": "Volume test campaign - FL"
      },
      {
        "id": 600,
        "name": "Mvolpe test campaign Stripe INR"
      },
      {
        "id": 601,
        "name": "Test campaign 2718 DKK"
      },
      {
        "id": 602,
        "name": "Mvolpe test campaign 2834"
      },
      {
        "id": 603,
        "name": "Mvolpe test campaign 2834 (Copy)"
      },
      {
        "id": 604,
        "name": "Mvolpe test campaign PayEngine"
      },
      {
        "id": 605,
        "name": "Mvolpe test campaign PR"
      },
      {
        "id": 606,
        "name": "Mvolpe test campaign 3017"
      },
      {
        "id": 607,
        "name": "Mvolpe test campaign NMI PR"
      },
      {
        "id": 608,
        "name": "Campaign 1R"
      },
      {
        "id": 609,
        "name": "Regression campaign VD - FL"
      },
      {
        "id": 610,
        "name": "Test 3125 NMI Paysafe"
      },
      {
        "id": 611,
        "name": "Regression campaign VD - FL (Copy)"
      },
      {
        "id": 612,
        "name": "Tristin Regression Campaign"
      },
      {
        "id": 613,
        "name": "Test computop campaign test - FL"
      },
      {
        "id": 614,
        "name": "Test computop campaign test delay off- FL"
      },
      {
        "id": 615,
        "name": "Tristin Regression Campaign (Copy)"
      },
      {
        "id": 616,
        "name": "Tristin Regression Campaign (Copy) (Copy)"
      },
      {
        "id": 617,
        "name": "Tristin Regression Campaign (Copy) (Copy) (Copy)"
      },
      {
        "id": 618,
        "name": "Test recalculate VD - FL"
      },
      {
        "id": 619,
        "name": "Test Smart dunning - FL"
      },
      {
        "id": 620,
        "name": "Test campaign NMI"
      },
      {
        "id": 2101,
        "name": "Test campaign 2888 NMI (Copy)"
      },
      {
        "id": 2102,
        "name": "Javi Test (Copy)"
      },
      {
        "id": 2104,
        "name": "jbt_test_campaign"
      },
      {
        "id": 2105,
        "name": "Test campaign 2888 NMI (Copy)"
      },
      {
        "id": 2106,
        "name": "Mvolpe 3315"
      },
      {
        "id": 2107,
        "name": "Mvolpe 3315 Braintree"
      },
      {
        "id": 2108,
        "name": "werytwry"
      },
      {
        "id": 2109,
        "name": "dfgsdfsdfgtsdfg"
      },
      {
        "id": 2111,
        "name": "dsfgrsdfg"
      },
      {
        "id": 2113,
        "name": "Campaign 1 mvolpe"
      },
      {
        "id": 2114,
        "name": "Campaign 2 mvolpe"
      },
      {
        "id": 2117,
        "name": "Javi Table Test"
      },
      {
        "id": 2120,
        "name": "jAVI"
      },
      {
        "id": 2122,
        "name": "Javi"
      },
      {
        "id": 2124,
        "name": "Test"
      },
      {
        "id": 2132,
        "name": "Javi Test New campaign (Copy)"
      },
      {
        "id": 2133,
        "name": "Mvolpe Braintree 3315"
      },
      {
        "id": 2135,
        "name": "Mvolpe 3440"
      },
      {
        "id": 2136,
        "name": "Javi Test (Copy)"
      },
      {
        "id": 2137,
        "name": "Javi Test (Copy)"
      },
      {
        "id": 2138,
        "name": "Javi GBP"
      },
      {
        "id": 2140,
        "name": "Test Shipstation campaign FL (Copy)"
      },
      {
        "id": 2141,
        "name": "Fluidpay test campaign - FL"
      },
      {
        "id": 2142,
        "name": "Tristin Ethoca testing"
      },
      {
        "id": 2143,
        "name": "wdwqd"
      },
      {
        "id": 2144,
        "name": "paypal braintree campaign - FL"
      },
      {
        "id": 2145,
        "name": "New Payment Gateway USD Generic"
      },
      {
        "id": 2146,
        "name": "Mvolpe campaign Checkout.com"
      },
      {
        "id": 2147,
        "name": "Mvolpe campaign Worldnet 3329"
      },
      {
        "id": 2148,
        "name": "Javi Test (Copy)"
      },
      {
        "id": 2149,
        "name": "Javi Test (Copy) (Copy)"
      },
      {
        "id": 2150,
        "name": "Adyen test regression - FL"
      },
      {
        "id": 2151,
        "name": "Tristin Hunt"
      },
      {
        "id": 2152,
        "name": "Mvolpe campaign eMerchant"
      },
      {
        "id": 2153,
        "name": "SM PayOn Camp"
      },
      {
        "id": 2154,
        "name": "Nutra SM Camp PG 754"
      },
      {
        "id": 2155,
        "name": "Nutra SM Camp Test1 PG 740"
      },
      {
        "id": 2156,
        "name": "Nutra SM NMI Camp"
      },
      {
        "id": 2157,
        "name": "Campaign test mvolpe 3682"
      },
      {
        "id": 2158,
        "name": "Javi Test (Copy)"
      },
      {
        "id": 2159,
        "name": "Offline Campaign - FL"
      },
      {
        "id": 2160,
        "name": "Mvolpe NMI JPY 3699"
      },
      {
        "id": 2161,
        "name": "Mvolpe NMI 3681"
      },
      {
        "id": 2162,
        "name": "Javi Test (Copy) (Copy)"
      },
      {
        "id": 2163,
        "name": "Mvolpe Auth net"
      },
      {
        "id": 2164,
        "name": "Mvolpe Pay.ON mvolpe"
      },
      {
        "id": 2165,
        "name": "Mvolpe Pay.ON mvolpe 2"
      },
      {
        "id": 2166,
        "name": "Mvolpe BlueSnap test"
      },
      {
        "id": 2167,
        "name": "Bluesnap Campaign general - FL"
      },
      {
        "id": 2168,
        "name": "Mvolpe Vantiv test"
      },
      {
        "id": 2169,
        "name": "Auth.net Campaign general - FL"
      },
      {
        "id": 2170,
        "name": "eMerchant test campaign - FL"
      },
      {
        "id": 2171,
        "name": "Bluesnap Campaign general JP/JPY - FL"
      },
      {
        "id": 2172,
        "name": "Mvolpe NMI 3959 Shipstation"
      },
      {
        "id": 2173,
        "name": "Javi Test (Copy) (Copy) (Copy)"
      },
      {
        "id": 2174,
        "name": "Javi Test - iDEAL"
      },
      {
        "id": 2175,
        "name": "Custom Bundle Rajani"
      },
      {
        "id": 2176,
        "name": "Dev 3220 Rajani"
      },
      {
        "id": 2177,
        "name": "Dev 3220 Rajani EURO"
      },
      {
        "id": 2178,
        "name": "Dev 3919 Rocketgate 3D"
      },
      {
        "id": 2179,
        "name": "Bug 231 - Test"
      },
      {
        "id": 2180,
        "name": "Dev 4020 - Stripe gateway"
      },
      {
        "id": 2181,
        "name": "Campaign Rajani2"
      },
      {
        "id": 2182,
        "name": "TestJyoti"
      },
      {
        "id": 2183,
        "name": "Mvolpe NMI 3959 Shipstation (Copy)"
      },
      {
        "id": 2184,
        "name": "Mvolpe PayU 4043"
      },
      {
        "id": 2185,
        "name": "Test for Design"
      },
      {
        "id": 2186,
        "name": "Campaign Rajani dLocal"
      },
      {
        "id": 2187,
        "name": "Campaign Rajani dLocal Brazilian"
      },
      {
        "id": 2188,
        "name": "TestJyoti (Copy)"
      },
      {
        "id": 2189,
        "name": "Campaign Rajani dLocal ARS"
      },
      {
        "id": 2190,
        "name": "Campaign Rajani BOB"
      },
      {
        "id": 2191,
        "name": "Javi is Active Test"
      },
      {
        "id": 2193,
        "name": "Javi is Active Test"
      },
      {
        "id": 2196,
        "name": "Javi is Active Test"
      },
      {
        "id": 2200,
        "name": "Campaign Rajani CLP"
      },
      {
        "id": 2202,
        "name": "Campaign Rajani COP"
      },
      {
        "id": 2203,
        "name": "Javi is Active Test"
      },
      {
        "id": 2204,
        "name": "Javi is Active Test"
      },
      {
        "id": 2205,
        "name": "Campaign Rajani BOBnew"
      },
      {
        "id": 2206,
        "name": "Campaign Rajani BOBnew (Copy)"
      },
      {
        "id": 2207,
        "name": "Campaign Rajani IDR"
      },
      {
        "id": 2208,
        "name": "Campaign Rajani INR"
      },
      {
        "id": 2209,
        "name": "Campaign Rajani MXN"
      },
      {
        "id": 2210,
        "name": "Campaign Rajani MYR"
      },
      {
        "id": 2211,
        "name": "Campaign Rajani NGN"
      },
      {
        "id": 2212,
        "name": "Campaign Rajani PEN"
      },
      {
        "id": 2213,
        "name": "Campaign Rajani PHP"
      },
      {
        "id": 2214,
        "name": "Campaign Rajani THB"
      },
      {
        "id": 2215,
        "name": "Campaign Rajani TRY"
      },
      {
        "id": 2216,
        "name": "Campaign Rajani VND"
      },
      {
        "id": 2217,
        "name": "Campaign Rajani ZAR"
      },
      {
        "id": 2218,
        "name": "Campaign Jyoti 4044X"
      },
      {
        "id": 2219,
        "name": "Campaign Rajani MYR (Copy)"
      },
      {
        "id": 2220,
        "name": "Jesse Custom Bundle"
      },
      {
        "id": 2221,
        "name": "Mvolpe 4044"
      },
      {
        "id": 2226,
        "name": "Updated Name"
      },
      {
        "id": 2227,
        "name": "Javi Test VD tests"
      },
      {
        "id": 2228,
        "name": "Updated Name"
      },
      {
        "id": 2229,
        "name": "MOGI Test"
      },
      {
        "id": 2231,
        "name": "swap_camp1"
      },
      {
        "id": 2232,
        "name": "Campaign - AC"
      },
      {
        "id": 2233,
        "name": "Javi test"
      },
      {
        "id": 2234,
        "name": "Padma Compaign"
      },
      {
        "id": 2235,
        "name": "Padma Campaign for cc billing"
      },
      {
        "id": 2236,
        "name": "Flow Test1"
      },
      {
        "id": 2237,
        "name": "Campaign created by Padma"
      },
      {
        "id": 2239,
        "name": "Acquired 3d test - FL (Copy)"
      },
      {
        "id": 2240,
        "name": "Acquired  test campign - FL"
      },
      {
        "id": 2241,
        "name": "Mvolpe 4052 stripe"
      },
      {
        "id": 2242,
        "name": "Javi test ACI PAYON"
      },
      {
        "id": 2243,
        "name": "Padma Campaign cc testing 4070"
      },
      {
        "id": 2244,
        "name": "Padma Campaign with out payment routing"
      },
      {
        "id": 2245,
        "name": "DEV-4128 Cascade, Reprocess, Force Gateway Issue"
      },
      {
        "id": 2246,
        "name": "TestJyoti (Copy)"
      },
      {
        "id": 2247,
        "name": "Javi Test (Copy)"
      },
      {
        "id": 2248,
        "name": "Mvolpe test"
      },
      {
        "id": 2249,
        "name": "DEV -3634 eMerchant pay"
      },
      {
        "id": 2250,
        "name": "Acquired Gateway GBP - AC4068"
      },
      {
        "id": 2251,
        "name": "SM Klaviyo NMI"
      },
      {
        "id": 2252,
        "name": "Maintain Campaign general - FL (Copy)"
      },
      {
        "id": 2253,
        "name": "Mvolpe Inovio test"
      },
      {
        "id": 2254,
        "name": "Mvolpe Inovio test (Copy)"
      },
      {
        "id": 2255,
        "name": "MVolpe test BUG EUR"
      },
      {
        "id": 2256,
        "name": "Javi Test (Copy) (Copy)"
      },
      {
        "id": 2257,
        "name": "TEST JyotiVD"
      },
      {
        "id": 2258,
        "name": "Klavio NMI Camp"
      },
      {
        "id": 2259,
        "name": "Mvolpe test campaign NMI"
      },
      {
        "id": 2285,
        "name": "Javi Test Stripe Test"
      },
      {
        "id": 2289,
        "name": "Updated Name_2289"
      },
      {
        "id": 2291,
        "name": "Updated Name_2289 (Copy)"
      },
      {
        "id": 2292,
        "name": "Updated Name_2292"
      },
      {
        "id": 2293,
        "name": "Updated Name_2292 (Copy)"
      },
      {
        "id": 2294,
        "name": "Kumar Test Campaign"
      },
      {
        "id": 2295,
        "name": "Giuliano Test Campaign"
      },
      {
        "id": 2296,
        "name": "Test_AC 4208"
      },
      {
        "id": 2297,
        "name": "TEST JyotiDeclineManager"
      },
      {
        "id": 2298,
        "name": "JyotiTestDR"
      },
      {
        "id": 2299,
        "name": "test"
      },
      {
        "id": 2300,
        "name": "Javi Test (Copy) (Copy) (Copy)"
      },
      {
        "id": 2301,
        "name": "Mvolpe test iBill"
      },
      {
        "id": 2302,
        "name": "JyotiTestIDIQ"
      },
      {
        "id": 2303,
        "name": "Javi Collection Campaign Tests"
      },
      {
        "id": 2304,
        "name": "Test Grace CRUD - FL"
      },
      {
        "id": 2305,
        "name": "Test Grace CRUD - FL (Copy)"
      },
      {
        "id": 2309,
        "name": "paul pepper pay pinless campaign test"
      },
      {
        "id": 2312,
        "name": "TEST JBT Campaign"
      },
      {
        "id": 2318,
        "name": "Campaign AC 4249"
      },
      {
        "id": 2319,
        "name": "Everyware test campaign - FL"
      },
      {
        "id": 2320,
        "name": "Marvel Campaigns"
      },
      {
        "id": 2321,
        "name": "Campaign AC 4257"
      },
      {
        "id": 2322,
        "name": "MVolpe dLocal ARS"
      },
      {
        "id": 2323,
        "name": "Jyoti Test 4100"
      },
      {
        "id": 2324,
        "name": "Javi Avalara Tests"
      },
      {
        "id": 2325,
        "name": "Campaign AC 4147"
      },
      {
        "id": 2326,
        "name": "Campaign - AC (Copy)"
      },
      {
        "id": 2327,
        "name": "Jyoti Blue snap Test"
      },
      {
        "id": 2328,
        "name": "Jyoti Bluesnap"
      },
      {
        "id": 2329,
        "name": "Javi Collection Campaign Tests (Copy)"
      },
      {
        "id": 2330,
        "name": "Javi Grace Period Campaign"
      },
      {
        "id": 2331,
        "name": "MVolpe Chargebacks"
      },
      {
        "id": 2332,
        "name": "MVolpe Chargebacks Dry Run"
      },
      {
        "id": 2334,
        "name": "Pauls dlocal test campaign"
      },
      {
        "id": 2335,
        "name": "JyotiTESTVD (Copy)"
      },
      {
        "id": 2336,
        "name": "kumar Collection Campaign Tests (Copy) of 2303"
      },
      {
        "id": 2337,
        "name": "MVolpe 4395 (NMI)"
      },
      {
        "id": 2338,
        "name": "JyotiTestDR_Cascade"
      },
      {
        "id": 2339,
        "name": "UYU Campaign test - FL"
      },
      {
        "id": 2340,
        "name": "Test"
      },
      {
        "id": 2342,
        "name": "pauls taxjar campaign with and without tax"
      },
      {
        "id": 2359,
        "name": "MVolpe test Checkout API"
      },
      {
        "id": 2360,
        "name": "iBill test campign - FL"
      },
      {
        "id": 2361,
        "name": "Test campaign with PR - FL"
      },
      {
        "id": 2362,
        "name": "Test campaign with PR with GW- FL"
      },
      {
        "id": 2363,
        "name": "Test campaign with PR - FL (Copy)"
      },
      {
        "id": 2364,
        "name": "Tristin ACI"
      },
      {
        "id": 2365,
        "name": "Javi Collection Campaign Tests 2 (Copy)"
      },
      {
        "id": 2366,
        "name": "MVolpe test Payment router"
      },
      {
        "id": 2367,
        "name": "Campaign - AC 4384"
      },
      {
        "id": 2368,
        "name": "Test 4521 Campaign"
      },
      {
        "id": 2369,
        "name": "Swap_campaign23"
      },
      {
        "id": 2370,
        "name": "Swap_campaign23_New"
      },
      {
        "id": 2373,
        "name": "MVolpe dLocal chile"
      },
      {
        "id": 2374,
        "name": "Demo Campaign 11/3/2022 Do not Touch"
      },
      {
        "id": 2375,
        "name": "Tristin NMI"
      },
      {
        "id": 2376,
        "name": "Test 4542 Campaign"
      },
      {
        "id": 2377,
        "name": "AC Campaign Collections"
      },
      {
        "id": 2378,
        "name": "Testing Do not change ty"
      },
      {
        "id": 2379,
        "name": "MVolpe 4521"
      },
      {
        "id": 2380,
        "name": "DEV-4475 test campaign - FL"
      },
      {
        "id": 2381,
        "name": "MVolpe 4050 Braintree"
      },
      {
        "id": 2382,
        "name": "4487_campaign"
      },
      {
        "id": 2383,
        "name": "4487_campaign_GRB"
      },
      {
        "id": 2384,
        "name": "MGF CAMPAIGN (Copy) (Copy) (Copy)"
      },
      {
        "id": 2385,
        "name": "add campaign ajay123"
      },
      {
        "id": 2386,
        "name": "Swapna Campaign 123"
      },
      {
        "id": 2387,
        "name": "Jyoti Test 4100 (Copy)"
      },
      {
        "id": 2388,
        "name": "Test 4531 Avalara V2"
      },
      {
        "id": 2389,
        "name": "SJ New Campaign"
      },
      {
        "id": 2390,
        "name": "3rd Test Campaign"
      },
      {
        "id": 2391,
        "name": "MVolpe Paypal"
      },
      {
        "id": 2392,
        "name": "CampaignNMI_USD Swapna"
      },
      {
        "id": 2393,
        "name": "Tristin NMI (Copy)"
      },
      {
        "id": 2395,
        "name": "Swapna Everyware Campaign Test"
      },
      {
        "id": 2396,
        "name": "Swapna Campaign EW"
      },
      {
        "id": 2397,
        "name": "swap camp BM Bill by day test"
      },
      {
        "id": 2398,
        "name": "Swapna Camp BM Test (recurring offer)"
      },
      {
        "id": 2399,
        "name": "Tristin ACI Payon"
      },
      {
        "id": 2400,
        "name": "MVolpe 4624 Vantiv"
      },
      {
        "id": 2401,
        "name": "Inovio test campaign - FL"
      },
      {
        "id": 2402,
        "name": "Test_4635_Campaign"
      },
      {
        "id": 2403,
        "name": "add campaign ajay12"
      },
      {
        "id": 2404,
        "name": "add campaign ajay123"
      },
      {
        "id": 2405,
        "name": "add campaign ajay123 9(recurring offer)"
      },
      {
        "id": 2406,
        "name": "Test_4576"
      },
      {
        "id": 2407,
        "name": "Test Campaign BRL"
      },
      {
        "id": 2408,
        "name": "test_4576_1"
      },
      {
        "id": 2409,
        "name": "Test_4576_12-05-2022"
      },
      {
        "id": 2410,
        "name": "MVolpe GooglePay NMI 4526"
      },
      {
        "id": 2411,
        "name": "SFTP Postcard Campaign Swapna"
      },
      {
        "id": 2412,
        "name": "SFTP Postcard Campaign Ajay"
      },
      {
        "id": 2413,
        "name": "Javi Payment Router DEMO campaign."
      },
      {
        "id": 2414,
        "name": "Test 4671"
      },
      {
        "id": 2416,
        "name": "Test-Ajay-4578"
      },
      {
        "id": 2418,
        "name": "Inovio DEV4578 test - FL"
      },
      {
        "id": 2419,
        "name": "Test 4270 USD"
      },
      {
        "id": 2420,
        "name": "Test 4270 EUR"
      },
      {
        "id": 2421,
        "name": "test 4396"
      }
    ]
  }
}
```


# Add Volume Discount

Create a new volume discount.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| name | Required | \- | String | The volume discount name |
| description | Optional | \- | String | The volume discount description |
| quantities | Required | \- | Array | Array of quantity objects associated with this volume discount. |
| quantities.\*_.tier_id_ | Required | \- | Integer | The quantity rule _TIER ID_ associated with the volume discount profile. |
| _quantities.\*_.lower_bound, | Required | \- | Integer | The minimum quantity value of the quantity rule that is required to apply the volume discount. |
| quantities.\*_.upper_bound_ | Required | \- | Integer | The maximum quantity value of the quantity rule that is required to apply the volume discount. |
| _quantities.\*_.discount_type_id | Required | \- | Integer | Flag that determines whether percent or dollar.  <br>1 = percent  <br>2 = dollar |
| quantities.\*.amount | Required | \- | Numeric | This is the discount value which can be either PERCENT or DOLLAR depending on the discount type. |
| products | Required | \- | Array | Array of product id's associated with the volume discount. |
| is_exclude_non_recurring | Required | \- | Integer Flag | Flag that determines whether or not the volume discount is active for non recurring products. |
| apply_to_type_id | Required | \- | Integer Flag | Flag that determines whether initial or recurring or it will apply for both.  <br>1 = Initial  <br>2 = Recurring  <br>3 = Both |

_**Response Data**_ _:_

Response parameters contained within the data field object:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The volume discount ID. |
| name | String | The volume discount name |
| description | String | The volume discount description |
| is_active | Integer Flag | The volume discount active status. |
| created_at | String | The volume discount creation timestamp. |
| updated_at | String | The volume discount updation timestamp. |
| created_by | Integer | The admin user ID that created the volume discount. |
| updated_by | Integer | The admin user ID that last updated the volume discount. |
| is_exclude_non_recurring | Integer Flag | Flag that determines whether or not the volume discount is active for non recurring products. |
| apply_to_type_id | Integer Flag | Flag that determines whether initial or recurring or it will apply for both.  <br>1 = Initial  <br>2 = Recurring  <br>3 = Both |
| quantities | Array | Array of quantity rule object associated with the volume discount. |
| quantities.\*.id | Integer | The quantity rule ID associated with the volume discount profile. |
| quantities.\*.volume_discount_id | Integer | The volume discount ID associated with the quantity rule. |
| quantities.\*.lower_bound | Integer | The minimum quantity value of the quantity rule that is required to apply the volume discount. |
| quantities.\*.upper_bound | Integer | The maximum quantity value of the quantity rule that is required to apply the volume discount. |
| quantities.\*.discount_type_id | Integer | Flag that determines whether percent or dollar.  <br>1 = percent  <br>2 = dollar |
| quantities.\*.amount | Numeric | This is the discount value which can be either PERCENT or DOLLAR depending on the discount type. |
| quantities.\*.created_at | String | The quantity rules profile creation timestamp. |
| quantities.\*.updated_at | String | The quantity rules profile updation timestamp. |
| products | Array | Array of product id's associated with the volume discount. |
| campaigns | Array | Array of campaign object associated with the volume discount profile. |
| campaigns.\*.id | Integer | The campaign ID |
| campaigns.\*.name | String | The campaign name |

```php
function addVolumeDiscount(AddVolumeDiscountRequest $body, string $domain, string $v2Ext): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AddVolumeDiscountRequest`](../../doc/models/add-volume-discount-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddVolumeDiscount`](../../doc/models/add-volume-discount.md).

## Example Usage

```php
$body = AddVolumeDiscountRequestBuilder::init(
    'Test 3',
    'This is optional description',
    [
        QuantityAddVolumeDiscountRequestBuilder::init(
            1,
            1,
            5,
            1,
            5
        )->build(),
        QuantityAddVolumeDiscountRequestBuilder::init(
            2,
            6,
            10,
            1,
            10
        )->build()
    ],
    [
        1,
        2
    ],
    true,
    3
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$volumeDiscountsController = $client->getVolumeDiscountsController();
$apiResponse = $volumeDiscountsController->addVolumeDiscount(
    $body,
    $domain,
    $v2Ext
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AddVolumeDiscount:';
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
    "id": 111,
    "name": "Test 3",
    "description": "This is optional description",
    "is_active": 1,
    "created_at": "2024-04-01T05:08:34.000000Z",
    "updated_at": "2024-04-01T05:08:34.000000Z",
    "created_by": 1000035,
    "updated_by": null,
    "is_exclude_non_recurring": 1,
    "apply_to_type_id": 3,
    "quantities": [
      {
        "id": 768,
        "volume_discount_id": 111,
        "lower_bound": 1,
        "upper_bound": 5,
        "discount_type_id": 1,
        "amount": "5.00",
        "created_at": "2024-04-01T05:08:34.000000Z",
        "updated_at": "2024-04-01T05:08:34.000000Z"
      },
      {
        "id": 769,
        "volume_discount_id": 111,
        "lower_bound": 6,
        "upper_bound": 10,
        "discount_type_id": 1,
        "amount": "10.00",
        "created_at": "2024-04-01T05:08:34.000000Z",
        "updated_at": "2024-04-01T05:08:34.000000Z"
      }
    ],
    "products": [
      1,
      2
    ],
    "campaigns": []
  }
}
```


# Copy Volume Discount

Copy an existing volume discount.

_**Response Data**_ _:_

Response parameters contained within the data field object:

| Field | Data Type | Description |
| --- | --- | --- |
| id | Integer | The volume discount ID. |
| name | String | The volume discount name |
| description | String | The volume discount description |
| is_active | Integer Flag | The volume discount active status. |
| created_at | String | The volume discount creation timestamp. |
| updated_at | String | The volume discount updation timestamp. |
| created_by | Integer | The admin user ID that created the volume discount. |
| updated_by | Integer | The admin user ID that last updated the volume discount. |
| is_exclude_non_recurring | Integer Flag | Flag that determines whether or not the volume discount is active for non recurring products. |
| apply_to_type_id | Integer Flag | Flag that determines whether initial or recurring or it will apply for both.  <br>1 = Initial  <br>2 = Recurring  <br>3 = Both |
| quantities | Array | Array of quantity rule object associated with the volume discount. |
| quantities.\*.id | Integer | The quantity rule ID associated with the volume discount profile. |
| quantities.\*.volume_discount_id | Integer | The volume discount ID associated with the quantity rule. |
| quantities.\*.lower_bound | Integer | The minimum quantity value of the quantity rule that is required to apply the volume discount. |
| quantities.\*.upper_bound | Integer | The maximum quantity value of the quantity rule that is required to apply the volume discount. |
| quantities.\*.discount_type_id | Integer | Flag that determines whether percent or dollar.  <br>1 = percent  <br>2 = dollar |
| quantities.\*.amount | Numeric | This is the discount value which can be either PERCENT or DOLLAR depending on the discount type. |
| quantities.\*.created_at | String | The quantity rules profile creation timestamp. |
| quantities.\*.updated_at | String | The quantity rules profile updation timestamp. |
| products | Array | Array of product id's associated with the volume discount. |
| campaigns | Array | Array of campaign object associated with the volume discount profile. |
| campaigns.\*.id | Integer | The campaign ID |
| campaigns.\*.name | String | The campaign name |

```php
function copyVolumeDiscount(string $domain, string $v2Ext, string $volumeDiscountId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `volumeDiscountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`CopyVolumeDiscount`](../../doc/models/copy-volume-discount.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$volumeDiscountId = 'volume_discount_id4';

$volumeDiscountsController = $client->getVolumeDiscountsController();
$apiResponse = $volumeDiscountsController->copyVolumeDiscount(
    $domain,
    $v2Ext,
    $volumeDiscountId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'CopyVolumeDiscount:';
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
    "id": 112,
    "name": "Tristin Volume Discount1 (Copy)",
    "description": "Tristin Discount Description",
    "is_active": 1,
    "created_at": "2024-04-01T08:10:50.000000Z",
    "updated_at": "2024-04-01T08:10:50.000000Z",
    "created_by": 1000035,
    "updated_by": null,
    "is_exclude_non_recurring": 1,
    "apply_to_type_id": 3,
    "quantities": [
      {
        "id": 770,
        "volume_discount_id": 112,
        "lower_bound": 2,
        "upper_bound": 5,
        "discount_type_id": 1,
        "amount": "5.00",
        "created_at": "2024-04-01T08:10:50.000000Z",
        "updated_at": "2024-04-01T08:10:50.000000Z"
      },
      {
        "id": 771,
        "volume_discount_id": 112,
        "lower_bound": 6,
        "upper_bound": 10,
        "discount_type_id": 1,
        "amount": "15.00",
        "created_at": "2024-04-01T08:10:50.000000Z",
        "updated_at": "2024-04-01T08:10:50.000000Z"
      },
      {
        "id": 772,
        "volume_discount_id": 112,
        "lower_bound": 11,
        "upper_bound": 15,
        "discount_type_id": 1,
        "amount": "25.00",
        "created_at": "2024-04-01T08:10:50.000000Z",
        "updated_at": "2024-04-01T08:10:50.000000Z"
      }
    ],
    "products": [],
    "campaigns": []
  }
}
```


# Relate the Campaign in Volume Discount

Attache campaign in volume discount.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| id | Required | \- | Integer | Volume Discount ID |
| is_replace | Optional | false | Bool | Replace Campaign Relationships Flag |
| campaigns | Required | \- | Array | Array of campaigns objects associated with this volume discount. |
| campaigns.\*.id | Required | \- | Integer | The Campaign _ID_ associated with the volume discount profile. |
| is_all_campaigns | Optional | false | Bool | All Campaigns Flag. |

```php
function relateTheCampaignInVolumeDiscount(
    RelateTheCampaignInVolumeDiscountRequest $body,
    string $domain,
    string $v2Ext,
    string $volumeDiscountId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RelateTheCampaignInVolumeDiscountRequest`](../../doc/models/relate-the-campaign-in-volume-discount-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `volumeDiscountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`AddRelateCampaignInVolumeDiscount`](../../doc/models/add-relate-campaign-in-volume-discount.md).

## Example Usage

```php
$body = RelateTheCampaignInVolumeDiscountRequestBuilder::init(
    1,
    false,
    [
        CampaignRelateTheCampaignInVolumeDiscountRequestBuilder::init(
            70,
            'test postman order view campaign'
        )->build(),
        CampaignRelateTheCampaignInVolumeDiscountRequestBuilder::init(
            110,
            'Test prospect configuration'
        )->build(),
        CampaignRelateTheCampaignInVolumeDiscountRequestBuilder::init(
            2417,
            'Swapna Avalara V2'
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$volumeDiscountId = 'volume_discount_id4';

$volumeDiscountsController = $client->getVolumeDiscountsController();
$apiResponse = $volumeDiscountsController->relateTheCampaignInVolumeDiscount(
    $body,
    $domain,
    $v2Ext,
    $volumeDiscountId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'AddRelateCampaignInVolumeDiscount:';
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


# Unrelate the Campaign in Volume Discount

Attache campaign in volume discount.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| id | Required | \- | Integer | Volume Discount ID |
| is_replace | Optional | false | Bool | Replace Campaign Relationships Flag |
| campaigns | Required | \- | Array | Array of campaigns objects associated with this volume discount. |
| campaigns.\*.id | Required | \- | Integer | The Campaign _ID_ associated with the volume discount profile. |
| is_all_campaigns | Optional | false | Bool | All Campaigns Flag. |

```php
function unrelateTheCampaignInVolumeDiscount(
    UnrelateTheCampaignInVolumeDiscountRequest $body,
    string $domain,
    string $v2Ext,
    string $volumeDiscountId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UnrelateTheCampaignInVolumeDiscountRequest`](../../doc/models/unrelate-the-campaign-in-volume-discount-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `volumeDiscountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UnrelateTheCampaignInVolumeDiscount`](../../doc/models/unrelate-the-campaign-in-volume-discount.md).

## Example Usage

```php
$body = UnrelateTheCampaignInVolumeDiscountRequestBuilder::init(
    1,
    false,
    [
        CampaignUnrelateTheCampaignInVolumeDiscountRequestBuilder::init(
            2417,
            'Swapna Avalara V2'
        )->build()
    ]
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$volumeDiscountId = 'volume_discount_id4';

$volumeDiscountsController = $client->getVolumeDiscountsController();
$apiResponse = $volumeDiscountsController->unrelateTheCampaignInVolumeDiscount(
    $body,
    $domain,
    $v2Ext,
    $volumeDiscountId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UnrelateTheCampaignInVolumeDiscount:';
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


# Update Volume Discount

Update an existing volume discount.

**Request Data**  
Request parameters expected during this API call:

| Field | Requirement | Default | Data Type | Description |
| --- | --- | --- | --- | --- |
| name | Required | \- | String | The volume discount name |
| description | Optional | \- | String | The volume discount description |
| quantities | Required | \- | Array | Array of quantity objects associated with this volume discount. |
| quantities.\*_.tier_id_ | Required | \- | Integer | The quantity rule _TIER ID_ associated with the volume discount profile. |
| _quantities.\*_.lower_bound, | Required | \- | Integer | The minimum quantity value of the quantity rule that is required to apply the volume discount. |
| quantities.\*_.upper_bound_ | Required | \- | Integer | The maximum quantity value of the quantity rule that is required to apply the volume discount. |
| _quantities.\*_.discount_type_id | Required | \- | Integer | Flag that determines whether percent or dollar.  <br>1 = percent  <br>2 = dollar |
| quantities.\*.amount | Required | \- | Numeric | This is the discount value which can be either PERCENT or DOLLAR depending on the discount type. |
| products | Required | \- | Array | Array of product id's associated with the volume discount. |
| is_exclude_non_recurring | Required | \- | Integer Flag | Flag that determines whether or not the volume discount is active for non recurring products. |
| apply_to_type_id | Required | \- | Integer Flag | Flag that determines whether initial or recurring or it will apply for both.  <br>1 = Initial  <br>2 = Recurring  <br>3 = Both |

```php
function updateVolumeDiscount(
    UpdateVolumeDiscountRequest $body,
    string $domain,
    string $v2Ext,
    string $volumeDiscountId
): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UpdateVolumeDiscountRequest`](../../doc/models/update-volume-discount-request.md) | Body, Required | - |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `volumeDiscountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`UpdateVolumeDiscount`](../../doc/models/update-volume-discount.md).

## Example Usage

```php
$body = UpdateVolumeDiscountRequestBuilder::init(
    'Test 3 -update',
    'This is optional description',
    [
        QuantityUpdateVolumeDiscountRequestBuilder::init(
            545,
            1,
            5,
            1,
            6
        )->build(),
        QuantityUpdateVolumeDiscountRequestBuilder::init(
            546,
            6,
            10,
            1,
            11
        )->build()
    ],
    [
        1,
        2
    ],
    true,
    3
)->build();

$domain = 'domain6';

$v2Ext = 'v2_ext8';

$volumeDiscountId = 'volume_discount_id4';

$volumeDiscountsController = $client->getVolumeDiscountsController();
$apiResponse = $volumeDiscountsController->updateVolumeDiscount(
    $body,
    $domain,
    $v2Ext,
    $volumeDiscountId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'UpdateVolumeDiscount:';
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
    "id": 3,
    "name": "Test 3 -update",
    "description": "This is optional description",
    "is_active": 1,
    "created_at": "2021-08-10T16:37:52.000000Z",
    "updated_at": "2024-04-01T06:50:34.000000Z",
    "created_by": 1000035,
    "updated_by": 1000035,
    "is_exclude_non_recurring": 1,
    "apply_to_type_id": 3,
    "quantities": [
      {
        "id": 545,
        "volume_discount_id": 3,
        "lower_bound": 1,
        "upper_bound": 5,
        "discount_type_id": 1,
        "amount": "6.00",
        "created_at": "2023-01-14T17:49:38.000000Z",
        "updated_at": "2024-04-01T06:56:21.000000Z"
      },
      {
        "id": 546,
        "volume_discount_id": 3,
        "lower_bound": 6,
        "upper_bound": 10,
        "discount_type_id": 1,
        "amount": "11.00",
        "created_at": "2023-01-14T17:49:38.000000Z",
        "updated_at": "2024-04-01T06:56:21.000000Z"
      }
    ],
    "products": [
      13,
      133,
      1,
      2
    ],
    "campaigns": [
      {
        "id": 22,
        "name": "REg 5.57 campaign"
      },
      {
        "id": 23,
        "name": "Pat_CustomBundleCamp-emty"
      }
    ]
  }
}
```


# Delete Volume Discount

Delete an existing volume discount.

```php
function deleteVolumeDiscount(string $domain, string $v2Ext, string $volumeDiscountId): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `domain` | `string` | Template, Required | - |
| `v2Ext` | `string` | Template, Required | - |
| `volumeDiscountId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`DeleteVolumeDiscount`](../../doc/models/delete-volume-discount.md).

## Example Usage

```php
$domain = 'domain6';

$v2Ext = 'v2_ext8';

$volumeDiscountId = 'volume_discount_id4';

$volumeDiscountsController = $client->getVolumeDiscountsController();
$apiResponse = $volumeDiscountsController->deleteVolumeDiscount(
    $domain,
    $v2Ext,
    $volumeDiscountId
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'DeleteVolumeDiscount:';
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

