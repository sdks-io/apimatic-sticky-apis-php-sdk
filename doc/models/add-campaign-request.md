
# Add Campaign Request

*This model accepts additional fields of type array.*

## Structure

`AddCampaignRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `isPrepaidBlocked` | `int` | Required | - | getIsPrepaidBlocked(): int | setIsPrepaidBlocked(int isPrepaidBlocked): void |
| `channelId` | `int` | Required | - | getChannelId(): int | setChannelId(int channelId): void |
| `gatewayId` | `int` | Required | - | getGatewayId(): int | setGatewayId(int gatewayId): void |
| `paymentMethods` | `string[]` | Required | - | getPaymentMethods(): array | setPaymentMethods(array paymentMethods): void |
| `offers` | `int[]` | Required | - | getOffers(): array | setOffers(array offers): void |
| `countries` | `int[]` | Required | - | getCountries(): array | setCountries(array countries): void |
| `shippingProfiles` | `int[]` | Required | - | getShippingProfiles(): array | setShippingProfiles(array shippingProfiles): void |
| `returnProfiles` | `string[]` | Required | - | getReturnProfiles(): array | setReturnProfiles(array returnProfiles): void |
| `couponProfiles` | `int[]` | Required | - | getCouponProfiles(): array | setCouponProfiles(array couponProfiles): void |
| `postbackProfiles` | `int[]` | Required | - | getPostbackProfiles(): array | setPostbackProfiles(array postbackProfiles): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Campaign",
  "description": "This is my first campaign",
  "is_prepaid_blocked": 1,
  "channel_id": 1,
  "gateway_id": 1,
  "payment_methods": [
    "amex",
    "aura",
    "diners",
    "discover"
  ],
  "offers": [
    1,
    2,
    3,
    4,
    5
  ],
  "countries": [
    1,
    2,
    3,
    4,
    5
  ],
  "shipping_profiles": [
    2,
    3,
    4,
    5,
    6
  ],
  "return_profiles": [],
  "coupon_profiles": [
    1,
    2,
    3,
    4,
    5
  ],
  "postback_profiles": [
    1,
    2,
    3,
    4,
    5
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

