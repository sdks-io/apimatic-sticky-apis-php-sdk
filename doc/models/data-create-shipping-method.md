
# Data Create Shipping Method

*This model accepts additional fields of type array.*

## Structure

`DataCreateShippingMethod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `freightCode` | `string` | Required | - | getFreightCode(): string | setFreightCode(string freightCode): void |
| `thresholdAmount` | `string` | Required | - | getThresholdAmount(): string | setThresholdAmount(string thresholdAmount): void |
| `thresholdChargeAmount` | `string` | Required | - | getThresholdChargeAmount(): string | setThresholdChargeAmount(string thresholdChargeAmount): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `amountTrial` | `string` | Required | - | getAmountTrial(): string | setAmountTrial(string amountTrial): void |
| `amountRecurring` | `string` | Required | - | getAmountRecurring(): string | setAmountRecurring(string amountRecurring): void |
| `type` | [`TypeData1`](../../doc/models/type-data-1.md) | Required | - | getType(): TypeData1 | setType(TypeData1 type): void |
| `serviceCode` | `string` | Required | - | getServiceCode(): string | setServiceCode(string serviceCode): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtData`](../../doc/models/updated-at-data.md) | Required | - | getUpdatedAt(): UpdatedAtData | setUpdatedAt(UpdatedAtData updatedAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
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
}
```

