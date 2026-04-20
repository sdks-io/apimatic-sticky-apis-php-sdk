
# Create Shipping Method

*This model accepts additional fields of type array.*

## Structure

`CreateShippingMethod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataCreateShippingMethod`](../../doc/models/data-create-shipping-method.md) | Required | - | getData(): DataCreateShippingMethod | setData(DataCreateShippingMethod data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "freight_code": "ADCFD",
    "threshold_amount": "50.02",
    "threshold_charge_amount": "50.02",
    "id": 17,
    "name": "Shipping API",
    "description": "Test Shipping API",
    "amount_trial": "10",
    "amount_recurring": "200",
    "type": {
      "id": 1,
      "name": "First Class Mail",
      "code": "FIRST",
      "created_at": {
        "date": "2021-03-07 21:08:28",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updated_at": "updated_at6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "service_code": "ABC",
    "created_at": {
      "date": "2022-03-03 13:01:24",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2022-03-03 13:01:24",
      "timezone_type": 3,
      "timezone": "America/New_York",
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

