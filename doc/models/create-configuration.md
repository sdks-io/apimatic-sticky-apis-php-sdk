
# Create Configuration

*This model accepts additional fields of type array.*

## Structure

`CreateConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataCreateConfiguration`](../../doc/models/data-create-configuration.md) | Required | - | getData(): DataCreateConfiguration | setData(DataCreateConfiguration data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "name": "name",
    "default_quantity": 1,
    "price": 9.99,
    "is_upsell": 1,
    "step_number": 3,
    "created_by": 2,
    "id": 1,
    "billing_model": {
      "id": 4,
      "name": "Every 15 Days",
      "expire_cycles": 0,
      "bill_by_type_id": 1,
      "bill_by_days": 15,
      "interval_day": 1,
      "interval_week": 1,
      "preserve_quantity": 0,
      "type_id": 0,
      "updated_by": 0,
      "created_by": 1,
      "update_in": "update_in0",
      "date_in": "2018-04-16 07:21:03",
      "buffer_days": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "product": {
      "id": 1,
      "name": "Flex Seal - Can",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "trial_product": {
      "id": 3,
      "name": "Flex Seal - 5 Gallon Bucket",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

