
# Add Volume Discount

*This model accepts additional fields of type array.*

## Structure

`AddVolumeDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataAddVolumeDiscount`](../../doc/models/data-add-volume-discount.md) | Required | - | getData(): DataAddVolumeDiscount | setData(DataAddVolumeDiscount data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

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
    "updated_by": "updated_by4",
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
        "updated_at": "2024-04-01T05:08:34.000000Z",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 769,
        "volume_discount_id": 111,
        "lower_bound": 6,
        "upper_bound": 10,
        "discount_type_id": 1,
        "amount": "10.00",
        "created_at": "2024-04-01T05:08:34.000000Z",
        "updated_at": "2024-04-01T05:08:34.000000Z",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "products": [
      1,
      2
    ],
    "campaigns": [],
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

