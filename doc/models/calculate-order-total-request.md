
# Calculate Order Total Request

*This model accepts additional fields of type array.*

## Structure

`CalculateOrderTotalRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `campaignId` | `int` | Required | - | getCampaignId(): int | setCampaignId(int campaignId): void |
| `shippingId` | `int` | Required | - | getShippingId(): int | setShippingId(int shippingId): void |
| `useTaxProvider` | `int` | Required | - | getUseTaxProvider(): int | setUseTaxProvider(int useTaxProvider): void |
| `offers` | [`OfferCalculateOrderTotalRequest[]`](../../doc/models/offer-calculate-order-total-request.md) | Required | - | getOffers(): array | setOffers(array offers): void |
| `location` | [`Location`](../../doc/models/location.md) | Required | - | getLocation(): Location | setLocation(Location location): void |
| `promo` | [`Promo`](../../doc/models/promo.md) | Required | - | getPromo(): Promo | setPromo(Promo promo): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "campaign_id": 18,
  "shipping_id": 4,
  "use_tax_provider": 0,
  "offers": [
    {
      "id": 16,
      "product_id": 2,
      "billing_model_id": 4,
      "quantity": 1,
      "trial": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "location": {
    "state": "FL",
    "country": "US",
    "postal_code": 33625,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "promo": {
    "code": "CODE100",
    "email": "newemail@test.com",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

