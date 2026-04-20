
# Shipping Profile

*This model accepts additional fields of type array.*

## Structure

`ShippingProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `amountTrial` | `string` | Required | - | getAmountTrial(): string | setAmountTrial(string amountTrial): void |
| `amountRecurring` | `string` | Required | - | getAmountRecurring(): string | setAmountRecurring(string amountRecurring): void |
| `type` | [`TypeShippingProfile`](../../doc/models/type-shipping-profile.md) | Required | - | getType(): TypeShippingProfile | setType(TypeShippingProfile type): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [UpdatedAt](../../doc/models/updated-at.md)\|null\|string | Required | This is a container for one-of cases. | getUpdatedAt(): | setUpdatedAt( updatedAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 2,
  "name": "Free Shipping",
  "amount_trial": "0.00",
  "amount_recurring": "0.00",
  "type": {
    "id": 1,
    "name": "Basic Mail",
    "code": "BASIC",
    "created_at": {
      "date": "2019-04-29 14:31:21.000000",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2019-05-15 08:24:50.000000",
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
  "created_at": {
    "date": "2019-04-29 15:09:28.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2019-05-15 08:24:59.000000",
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

