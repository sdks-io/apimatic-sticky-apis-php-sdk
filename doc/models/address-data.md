
# Address Data

*This model accepts additional fields of type array.*

## Structure

`AddressData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `firstName` | `string` | Required | - | getFirstName(): string | setFirstName(string firstName): void |
| `lastName` | `string` | Required | - | getLastName(): string | setLastName(string lastName): void |
| `email` | `string` | Required | - | getEmail(): string | setEmail(string email): void |
| `phone` | `string` | Required | - | getPhone(): string | setPhone(string phone): void |
| `phoneKey` | `string` | Required | - | getPhoneKey(): string | setPhoneKey(string phoneKey): void |
| `street` | `string` | Required | - | getStreet(): string | setStreet(string street): void |
| `street2` | `?string` | Required | - | getStreet2(): ?string | setStreet2(?string street2): void |
| `city` | `string` | Required | - | getCity(): string | setCity(string city): void |
| `state` | `string` | Required | - | getState(): string | setState(string state): void |
| `zip` | `string` | Required | - | getZip(): string | setZip(string zip): void |
| `isDefault` | `int` | Required | - | getIsDefault(): int | setIsDefault(int isDefault): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `deletedAt` | `?string` | Required | - | getDeletedAt(): ?string | setDeletedAt(?string deletedAt): void |
| `country` | `string` | Required | - | getCountry(): string | setCountry(string country): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | `?string` | Required | - | getUpdator(): ?string | setUpdator(?string updator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 7,
  "first_name": "Rodger",
  "last_name": "Heaney",
  "email": "wwright@limelightcrm.com",
  "phone": "619-319-0487",
  "phone_key": "6193190487",
  "street": "1917 Juston Garden Mount",
  "street_2": "street_22",
  "city": "Eraport",
  "state": "OK",
  "zip": "10839-7197",
  "is_default": 0,
  "created_at": "2019-06-26 10:24:27",
  "updated_at": "2019-06-26 10:25:56",
  "deleted_at": "deleted_at2",
  "country": "US",
  "creator": {
    "department_id": 3,
    "id": 2,
    "is_active": 1,
    "name": "Senior Developer",
    "email": "no-reply@limelightcrm.com",
    "call_center_provider_id": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updator": "updator0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

