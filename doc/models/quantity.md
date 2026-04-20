
# Quantity

*This model accepts additional fields of type array.*

## Structure

`Quantity`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?int` | Optional | - | getId(): ?int | setId(?int id): void |
| `volumeDiscountId` | `?int` | Optional | - | getVolumeDiscountId(): ?int | setVolumeDiscountId(?int volumeDiscountId): void |
| `lowerBound` | `?int` | Optional | - | getLowerBound(): ?int | setLowerBound(?int lowerBound): void |
| `upperBound` | `?int` | Optional | - | getUpperBound(): ?int | setUpperBound(?int upperBound): void |
| `discountTypeId` | `?int` | Optional | - | getDiscountTypeId(): ?int | setDiscountTypeId(?int discountTypeId): void |
| `amount` | `?string` | Optional | - | getAmount(): ?string | setAmount(?string amount): void |
| `createdAt` | `?string` | Optional | - | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `updatedAt` | `?string` | Optional | - | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 754,
  "volume_discount_id": 1,
  "lower_bound": 6,
  "upper_bound": 10,
  "discount_type_id": 1,
  "amount": "20.00",
  "created_at": "2023-08-16T21:17:22.000000Z",
  "updated_at": "2023-08-16T21:17:22.000000Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

