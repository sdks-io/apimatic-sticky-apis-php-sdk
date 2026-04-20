
# Billing Model Data 6

*This model accepts additional fields of type array.*

## Structure

`BillingModelData6`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `expireCycles` | `int` | Required | - | getExpireCycles(): int | setExpireCycles(int expireCycles): void |
| `bufferDays` | `int` | Required | - | getBufferDays(): int | setBufferDays(int bufferDays): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [UpdatedAt](../../doc/models/updated-at.md)\|null\|[UpdatedAt](../../doc/models/updated-at.md)OneOf1 | Required | This is a container for one-of cases. | getUpdatedAt(): | setUpdatedAt( updatedAt): void |
| `type` | [`TypeBillingModel`](../../doc/models/type-billing-model.md) | Required | - | getType(): TypeBillingModel | setType(TypeBillingModel type): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | [Updator](../../doc/models/updator.md)\|null\|[Updator](../../doc/models/updator.md)OneOf1 | Required | This is a container for one-of cases. | getUpdator(): | setUpdator( updator): void |
| `discount` | [DiscountOneOf0](../../doc/models/discount-one-of-0.md)\|null\|string | Required | This is a container for one-of cases. | getDiscount(): | setDiscount( discount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 2,
  "name": "Straight Sale",
  "expire_cycles": 1,
  "buffer_days": 0,
  "created_at": {
    "date": "2019-04-29 14:31:18.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "date8",
    "timezone_type": 26,
    "timezone": "timezone4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "type": {
    "id": 0,
    "name": "Straight Sale",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "creator": {
    "department_id": 0,
    "id": 999998,
    "is_active": 1,
    "name": "Lime Light CRM API",
    "email": "admin@limelightcrm.com",
    "call_center_provider_id": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updator": {
    "department_id": 84,
    "id": 70,
    "is_active": 90,
    "name": "name6",
    "email": "email0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "discount": {
    "percent": 0,
    "amount": "10.00",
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

