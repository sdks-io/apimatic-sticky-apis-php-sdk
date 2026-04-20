
# Update Volume Discount

*This model accepts additional fields of type array.*

## Structure

`UpdateVolumeDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataUpdateVolumeDiscount`](../../doc/models/data-update-volume-discount.md) | Required | - | getData(): DataUpdateVolumeDiscount | setData(DataUpdateVolumeDiscount data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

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
        "updated_at": "2024-04-01T06:56:21.000000Z",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 546,
        "volume_discount_id": 3,
        "lower_bound": 6,
        "upper_bound": 10,
        "discount_type_id": 1,
        "amount": "11.00",
        "created_at": "2023-01-14T17:49:38.000000Z",
        "updated_at": "2024-04-01T06:56:21.000000Z",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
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
        "name": "REg 5.57 campaign",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 23,
        "name": "Pat_CustomBundleCamp-emty",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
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

