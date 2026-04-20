
# Billing Model Data 3

*This model accepts additional fields of type array.*

## Structure

`BillingModelData3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `expireCycles` | `int` | Required | - | getExpireCycles(): int | setExpireCycles(int expireCycles): void |
| `billByTypeId` | `int` | Required | - | getBillByTypeId(): int | setBillByTypeId(int billByTypeId): void |
| `billByDays` | `int` | Required | - | getBillByDays(): int | setBillByDays(int billByDays): void |
| `intervalDay` | `int` | Required | - | getIntervalDay(): int | setIntervalDay(int intervalDay): void |
| `intervalWeek` | `int` | Required | - | getIntervalWeek(): int | setIntervalWeek(int intervalWeek): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `updatedBy` | `int` | Required | - | getUpdatedBy(): int | setUpdatedBy(int updatedBy): void |
| `createdBy` | `int` | Required | - | getCreatedBy(): int | setCreatedBy(int createdBy): void |
| `bufferDays` | `int` | Required | - | getBufferDays(): int | setBufferDays(int bufferDays): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | `?string` | Required | - | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `isArchived` | `int` | Required | - | getIsArchived(): int | setIsArchived(int isArchived): void |
| `isPreserveQuantity` | `int` | Required | - | getIsPreserveQuantity(): int | setIsPreserveQuantity(int isPreserveQuantity): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 4,
  "name": "Every 15 Days",
  "expire_cycles": 0,
  "bill_by_type_id": 1,
  "bill_by_days": 15,
  "interval_day": 1,
  "interval_week": 1,
  "type_id": 0,
  "updated_by": 0,
  "created_by": 1,
  "buffer_days": 0,
  "created_at": {
    "date": "2018-04-16 07:21:03.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": "updated_at6",
  "is_archived": 0,
  "is_preserve_quantity": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

