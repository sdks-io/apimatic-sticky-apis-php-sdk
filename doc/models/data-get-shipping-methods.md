
# Data Get Shipping Methods

*This model accepts additional fields of type array.*

## Structure

`DataGetShippingMethods`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `freightCode` | `string` | Required | - | getFreightCode(): string | setFreightCode(string freightCode): void |
| `thresholdAmount` | `?string` | Required | - | getThresholdAmount(): ?string | setThresholdAmount(?string thresholdAmount): void |
| `thresholdChargeAmount` | `?string` | Required | - | getThresholdChargeAmount(): ?string | setThresholdChargeAmount(?string thresholdChargeAmount): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `amountTrial` | `string` | Required | - | getAmountTrial(): string | setAmountTrial(string amountTrial): void |
| `amountRecurring` | `string` | Required | - | getAmountRecurring(): string | setAmountRecurring(string amountRecurring): void |
| `type` | [`TypeData1`](../../doc/models/type-data-1.md) | Required | - | getType(): TypeData1 | setType(TypeData1 type): void |
| `serviceCode` | `string` | Required | - | getServiceCode(): string | setServiceCode(string serviceCode): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [UpdatedAt](../../doc/models/updated-at.md)\|null\|string | Required | This is a container for one-of cases. | getUpdatedAt(): | setUpdatedAt( updatedAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "freight_code": "",
  "threshold_amount": "threshold_amount8",
  "threshold_charge_amount": "threshold_charge_amount4",
  "id": 2,
  "name": "Shipping 1",
  "description": "fixed_shipping",
  "amount_trial": "0",
  "amount_recurring": "0",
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
  "service_code": "N/A",
  "created_at": {
    "date": "2021-03-12 14:32:48",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2021-10-06 15:14:02",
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

