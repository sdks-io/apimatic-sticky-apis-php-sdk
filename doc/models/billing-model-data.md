
# Billing Model Data

*This model accepts additional fields of type array.*

## Structure

`BillingModelData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `expireCycles` | `int` | Required | - | getExpireCycles(): int | setExpireCycles(int expireCycles): void |
| `bufferDays` | `int` | Required | - | getBufferDays(): int | setBufferDays(int bufferDays): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [UpdatedAt](../../doc/models/updated-at.md)\|null\|string | Required | This is a container for one-of cases. | getUpdatedAt(): | setUpdatedAt( updatedAt): void |
| `isArchived` | `int` | Required | - | getIsArchived(): int | setIsArchived(int isArchived): void |
| `isPreserveQuantity` | `int` | Required | - | getIsPreserveQuantity(): int | setIsPreserveQuantity(int isPreserveQuantity): void |
| `isDefault` | `?string` | Required | - | getIsDefault(): ?string | setIsDefault(?string isDefault): void |
| `week` | `int` | Required | - | getWeek(): int | setWeek(int week): void |
| `day` | `int` | Required | - | getDay(): int | setDay(int day): void |
| `days` | `int` | Required | - | getDays(): int | setDays(int days): void |
| `date` | `int` | Required | - | getDate(): int | setDate(int date): void |
| `dates` | array<[Date](../../doc/models/date.md)\|[Date](../../doc/models/date.md)OneOf1> | Required | This is Array of a container for one-of cases. | getDates(): array | setDates(array dates): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `type` | [`TypeBillingModel`](../../doc/models/type-billing-model.md) | Required | - | getType(): TypeBillingModel | setType(TypeBillingModel type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 3,
  "name": "Every 7 Days",
  "expire_cycles": 0,
  "buffer_days": 0,
  "created_at": {
    "date": "2019-04-29 15:14:41",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2019-05-14 14:30:09",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "is_archived": 0,
  "is_preserve_quantity": 1,
  "is_default": "is_default0",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

