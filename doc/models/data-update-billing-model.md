
# Data Update Billing Model

*This model accepts additional fields of type array.*

## Structure

`DataUpdateBillingModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtData`](../../doc/models/updated-at-data.md) | Required | - | getUpdatedAt(): UpdatedAtData | setUpdatedAt(UpdatedAtData updatedAt): void |
| `isArchived` | `int` | Required | - | getIsArchived(): int | setIsArchived(int isArchived): void |
| `isPreserveQuantity` | `int` | Required | - | getIsPreserveQuantity(): int | setIsPreserveQuantity(int isPreserveQuantity): void |
| `isDefault` | `?string` | Required | - | getIsDefault(): ?string | setIsDefault(?string isDefault): void |
| `date` | `int` | Required | - | getDate(): int | setDate(int date): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `type` | [`TypeData`](../../doc/models/type-data.md) | Required | - | getType(): TypeData | setType(TypeData type): void |
| `frequency` | `int` | Required | - | getFrequency(): int | setFrequency(int frequency): void |
| `frequencyTypeId` | `int` | Required | - | getFrequencyTypeId(): int | setFrequencyTypeId(int frequencyTypeId): void |
| `creator` | [`CreatorData`](../../doc/models/creator-data.md) | Required | - | getCreator(): CreatorData | setCreator(CreatorData creator): void |
| `updator` | [`UpdatorData1`](../../doc/models/updator-data-1.md) | Required | - | getUpdator(): UpdatorData1 | setUpdator(UpdatorData1 updator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 22,
  "name": "Updated Name",
  "created_at": {
    "date": "2018-04-20 16:01:36",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2021-08-17 10:11:59",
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
  "date": 15,
  "description": "Bills on the 15th day of the month",
  "type": {
    "id": 2,
    "name": "Bill by date",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "frequency": 1,
  "frequency_type_id": 1,
  "creator": {
    "department_id": 3,
    "timezone": "America/New_York",
    "id": 2,
    "is_active": 1,
    "name": "Senior Developer",
    "email": "developers@sticky.io",
    "call_center_provider_id": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updator": {
    "department_id": 20,
    "timezone": "America/New_York",
    "id": 1000035,
    "is_active": 1,
    "name": "ADmin",
    "email": "admin@testing.com",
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

