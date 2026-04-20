
# Billing Model Data 1

*This model accepts additional fields of type array.*

## Structure

`BillingModelData1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `expireCycles` | `int` | Required | - | getExpireCycles(): int | setExpireCycles(int expireCycles): void |
| `bufferDays` | `int` | Required | - | getBufferDays(): int | setBufferDays(int bufferDays): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtBillingModel`](../../doc/models/updated-at-billing-model.md) | Required | - | getUpdatedAt(): UpdatedAtBillingModel | setUpdatedAt(UpdatedAtBillingModel updatedAt): void |
| `isArchived` | `int` | Required | - | getIsArchived(): int | setIsArchived(int isArchived): void |
| `isPreserveQuantity` | `int` | Required | - | getIsPreserveQuantity(): int | setIsPreserveQuantity(int isPreserveQuantity): void |
| `isDefault` | `?string` | Required | - | getIsDefault(): ?string | setIsDefault(?string isDefault): void |
| `week` | `int` | Required | - | getWeek(): int | setWeek(int week): void |
| `day` | `int` | Required | - | getDay(): int | setDay(int day): void |
| `days` | `int` | Required | - | getDays(): int | setDays(int days): void |
| `date` | `int` | Required | - | getDate(): int | setDate(int date): void |
| `dates` | `string[]` | Required | - | getDates(): array | setDates(array dates): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `type` | [`TypeBillingModel`](../../doc/models/type-billing-model.md) | Required | - | getType(): TypeBillingModel | setType(TypeBillingModel type): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | [`UpdatorBillingModel`](../../doc/models/updator-billing-model.md) | Required | - | getUpdator(): UpdatorBillingModel | setUpdator(UpdatorBillingModel updator): void |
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
  "is_archived": 0,
  "is_preserve_quantity": 1,
  "is_default": "is_default2",
  "week": 0,
  "day": 0,
  "days": 7,
  "date": 7,
  "dates": [],
  "description": "Bills every 7 days",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

