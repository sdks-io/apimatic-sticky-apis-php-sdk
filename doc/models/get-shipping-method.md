
# Get Shipping Method

*This model accepts additional fields of type array.*

## Structure

`GetShippingMethod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetShippingMethod`](../../doc/models/data-get-shipping-method.md) | Required | - | getData(): DataGetShippingMethod | setData(DataGetShippingMethod data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "freight_code": "QWERTY",
    "threshold_amount": "199.99",
    "threshold_charge_amount": "15.99",
    "id": 16,
    "name": "FedEx",
    "description": "FedEx",
    "amount_trial": "5.00",
    "amount_recurring": "5.00",
    "type": {
      "id": 4,
      "name": "ALPHA",
      "code": "ALPHA",
      "created_at": {
        "date": "2022-01-13 11:18:17",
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
    "service_code": "CODE",
    "created_at": {
      "date": "2022-01-13 11:27:17",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2022-03-03 10:27:12",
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

