
# Billing Model Data 4

*This model accepts additional fields of type array.*

## Structure

`BillingModelData4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `expireCycles` | `int` | Required | - | getExpireCycles(): int | setExpireCycles(int expireCycles): void |
| `bufferDays` | `int` | Required | - | getBufferDays(): int | setBufferDays(int bufferDays): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtBillingModel`](../../doc/models/updated-at-billing-model.md) | Required | - | getUpdatedAt(): UpdatedAtBillingModel | setUpdatedAt(UpdatedAtBillingModel updatedAt): void |
| `type` | [`TypeBillingModel`](../../doc/models/type-billing-model.md) | Required | - | getType(): TypeBillingModel | setType(TypeBillingModel type): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | [`UpdatorBillingModel`](../../doc/models/updator-billing-model.md) | Required | - | getUpdator(): UpdatorBillingModel | setUpdator(UpdatorBillingModel updator): void |
| `discount` | `?string` | Required | - | getDiscount(): ?string | setDiscount(?string discount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 3,
  "name": "Every 7 Days",
  "expire_cycles": 0,
  "buffer_days": 0,
  "created_at": {
    "date": "2019-04-29 15:14:41.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2019-05-14 14:30:09.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "type": {
    "id": 1,
    "name": "Bill by cycle",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "creator": {
    "department_id": 3,
    "id": 2,
    "is_active": 1,
    "name": "Primary Admin",
    "email": "developers@limelightcrm.com",
    "call_center_provider_id": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updator": {
    "department_id": 0,
    "id": 1,
    "is_active": 1,
    "name": "Lime Light CRM",
    "email": "admin@limelightcrm.com",
    "call_center_provider_id": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "discount": "discount8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

