
# Datum Get Billing Models

*This model accepts additional fields of type array.*

## Structure

`DatumGetBillingModels`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `expireCycles` | `int` | Required | - | getExpireCycles(): int | setExpireCycles(int expireCycles): void |
| `bufferDays` | `int` | Required | - | getBufferDays(): int | setBufferDays(int bufferDays): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [UpdatedAt](../../doc/models/updated-at.md)\|null\|[UpdatedAt](../../doc/models/updated-at.md)OneOf1 | Required | This is a container for one-of cases. | getUpdatedAt(): | setUpdatedAt( updatedAt): void |
| `isArchived` | `int` | Required | - | getIsArchived(): int | setIsArchived(int isArchived): void |
| `isPreserveQuantity` | `int` | Required | - | getIsPreserveQuantity(): int | setIsPreserveQuantity(int isPreserveQuantity): void |
| `isDefault` | int\|null\|string\|null | Required | This is a container for one-of cases. | getIsDefault(): | setIsDefault( isDefault): void |
| `week` | `int` | Required | - | getWeek(): int | setWeek(int week): void |
| `day` | `int` | Required | - | getDay(): int | setDay(int day): void |
| `days` | `int` | Required | - | getDays(): int | setDays(int days): void |
| `date` | `int` | Required | - | getDate(): int | setDate(int date): void |
| `dates` | array<[Date](../../doc/models/date.md)\|[Date](../../doc/models/date.md)OneOf1> | Required | This is Array of a container for one-of cases. | getDates(): array | setDates(array dates): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `type` | [Type](../../doc/models/type.md)\|null\|[Type](../../doc/models/type.md)OneOf1 | Required | This is a container for one-of cases. | getType(): | setType( type): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | [Updator](../../doc/models/updator.md)\|null\|[Updator](../../doc/models/updator.md)OneOf1 | Required | This is a container for one-of cases. | getUpdator(): | setUpdator( updator): void |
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
  "is_archived": 0,
  "is_preserve_quantity": 0,
  "is_default": 1,
  "week": 0,
  "day": 0,
  "days": 0,
  "date": 0,
  "dates": [],
  "description": "Straight Sale",
  "type": {
    "id": 46,
    "name": "name0",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

