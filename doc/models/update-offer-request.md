
# Update Offer Request

*This model accepts additional fields of type array.*

## Structure

`UpdateOfferRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `offerId` | `int` | Required | - | getOfferId(): int | setOfferId(int offerId): void |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "offer_id": 1,
  "product_id": 2,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

