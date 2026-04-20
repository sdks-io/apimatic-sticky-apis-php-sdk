
# Offer Calculate Order Total Request

*This model accepts additional fields of type array.*

## Structure

`OfferCalculateOrderTotalRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `billingModelId` | `int` | Required | - | getBillingModelId(): int | setBillingModelId(int billingModelId): void |
| `quantity` | `int` | Required | - | getQuantity(): int | setQuantity(int quantity): void |
| `trial` | `int` | Required | - | getTrial(): int | setTrial(int trial): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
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
```

