
# Data Update Address

*This model accepts additional fields of type array.*

## Structure

`DataUpdateAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `firstName` | `string` | Required | - | getFirstName(): string | setFirstName(string firstName): void |
| `lastName` | `string` | Required | - | getLastName(): string | setLastName(string lastName): void |
| `email` | `string` | Required | - | getEmail(): string | setEmail(string email): void |
| `phone` | `string` | Required | - | getPhone(): string | setPhone(string phone): void |
| `street` | `string` | Required | - | getStreet(): string | setStreet(string street): void |
| `street2` | `string` | Required | - | getStreet2(): string | setStreet2(string street2): void |
| `city` | `string` | Required | - | getCity(): string | setCity(string city): void |
| `state` | `string` | Required | - | getState(): string | setState(string state): void |
| `zip` | `string` | Required | - | getZip(): string | setZip(string zip): void |
| `isDefault` | `int` | Required | - | getIsDefault(): int | setIsDefault(int isDefault): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `deletedAt` | `?string` | Required | - | getDeletedAt(): ?string | setDeletedAt(?string deletedAt): void |
| `country` | `string` | Required | - | getCountry(): string | setCountry(string country): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | [`UpdatorData`](../../doc/models/updator-data.md) | Required | - | getUpdator(): UpdatorData | setUpdator(UpdatorData updator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 6,
  "first_name": "Delphina",
  "last_name": "Conns",
  "email": "new@email.com",
  "phone": "(639)470-8510",
  "street": "7422 Dare Dale Vista Rd",
  "street_2": "Unit 123",
  "city": "Hudsonton",
  "state": "CT",
  "zip": "00502",
  "is_default": 1,
  "created_at": "2019-06-10 13:30:20",
  "updated_at": "2019-06-10 14:05:42",
  "deleted_at": "deleted_at8",
  "country": "US",
  "creator": {
    "department_id": 3,
    "id": 2,
    "is_active": 1,
    "name": "Senior Developer",
    "email": "developers@limelightcrm.com",
    "call_center_provider_id": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updator": {
    "department_id": 3,
    "id": 2,
    "is_active": 1,
    "name": "Senior Developer",
    "email": "developers@limelightcrm.com",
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

