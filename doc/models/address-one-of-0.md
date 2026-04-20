
# Address One of 0

*This model accepts additional fields of type array.*

## Structure

`AddressOneOf0`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?int` | Optional | - | getId(): ?int | setId(?int id): void |
| `uuid` | `?string` | Optional | - | getUuid(): ?string | setUuid(?string uuid): void |
| `firstName` | `?string` | Optional | - | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | - | getLastName(): ?string | setLastName(?string lastName): void |
| `email` | `?string` | Optional | - | getEmail(): ?string | setEmail(?string email): void |
| `phone` | `?string` | Optional | - | getPhone(): ?string | setPhone(?string phone): void |
| `phoneKey` | `?string` | Optional | - | getPhoneKey(): ?string | setPhoneKey(?string phoneKey): void |
| `street` | `?string` | Optional | - | getStreet(): ?string | setStreet(?string street): void |
| `street2` | `?string` | Optional | - | getStreet2(): ?string | setStreet2(?string street2): void |
| `city` | `?string` | Optional | - | getCity(): ?string | setCity(?string city): void |
| `state` | `?string` | Optional | - | getState(): ?string | setState(?string state): void |
| `zip` | `?string` | Optional | - | getZip(): ?string | setZip(?string zip): void |
| `isDefault` | `?int` | Optional | - | getIsDefault(): ?int | setIsDefault(?int isDefault): void |
| `createdAt` | `?string` | Optional | - | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `updatedAt` | `?string` | Optional | - | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `deletedAt` | `?string` | Optional | - | getDeletedAt(): ?string | setDeletedAt(?string deletedAt): void |
| `country` | `?string` | Optional | - | getCountry(): ?string | setCountry(?string country): void |
| `creator` | [Creator](../../doc/models/creator.md)\|null\|[[Creator](../../doc/models/creator.md)OneOf0]($m/[Creator](../../doc/models/creator.md)_OneOf0)\|null | Optional | This is a container for one-of cases. | getCreator(): | setCreator( creator): void |
| `updator` | [Updator](../../doc/models/updator.md)\|null\|[Updator](../../doc/models/updator.md)OneOf1\|string\|null | Optional | This is a container for one-of cases. | getUpdator(): | setUpdator( updator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 1,
  "uuid": "9920966b-3603-11ea-ac6b-128d3a43b06f",
  "first_name": "Paul",
  "last_name": "Ester",
  "email": "peszter@test.com",
  "phone": "8135551212",
  "phone_key": "8135551212",
  "street": "123 Any St",
  "street_2": null,
  "city": "Tampa",
  "state": "FL",
  "zip": "33594",
  "is_default": 0,
  "created_at": "2019-07-25 08:46:18",
  "updated_at": "2019-11-20 09:42:55",
  "deleted_at": null,
  "country": "US",
  "creator": {
    "department_id": 0,
    "id": 1,
    "is_active": 1,
    "name": "sticky.io",
    "email": "admin@sticky.io",
    "call_center_provider_id": 0
  },
  "updator": null,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

