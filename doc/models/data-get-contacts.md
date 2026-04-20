
# Data Get Contacts

*This model accepts additional fields of type array.*

## Structure

`DataGetContacts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `email` | `string` | Required | - | getEmail(): string | setEmail(string email): void |
| `originId` | `int` | Required | - | getOriginId(): int | setOriginId(int originId): void |
| `isMember` | `int` | Required | - | getIsMember(): int | setIsMember(int isMember): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `firstName` | `string` | Required | - | getFirstName(): string | setFirstName(string firstName): void |
| `lastName` | `string` | Required | - | getLastName(): string | setLastName(string lastName): void |
| `phone` | `string` | Required | - | getPhone(): string | setPhone(string phone): void |
| `phoneKey` | `string` | Required | - | getPhoneKey(): string | setPhoneKey(string phoneKey): void |
| `optedCommunications` | `int` | Required | - | getOptedCommunications(): int | setOptedCommunications(int optedCommunications): void |
| `customFields` | array<[CustomField](../../doc/models/custom-field.md)\|[CustomField](../../doc/models/custom-field.md)OneOf1> | Required | This is Array of a container for one-of cases. | getCustomFields(): array | setCustomFields(array customFields): void |
| `addresses` | array<[AddressOneOf0](../../doc/models/address-one-of-0.md)\|string> | Required | This is Array of a container for one-of cases. | getAddresses(): array | setAddresses(array addresses): void |
| `notes` | array<[Note](../../doc/models/note.md)\|string> | Required | This is Array of a container for one-of cases. | getNotes(): array | setNotes(array notes): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 88,
  "email": "email6",
  "origin_id": 138,
  "is_member": 148,
  "created_at": "created_at8",
  "first_name": "first_name0",
  "last_name": "last_name8",
  "phone": "phone0",
  "phone_key": "phone_key2",
  "opted_communications": 224,
  "custom_fields": [
    {
      "id": 88,
      "field_type_id": 36,
      "name": "name8",
      "token_key": "token_key4",
      "is_multi": 60,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "addresses": [
    {
      "id": 32,
      "uuid": "uuid4",
      "first_name": "first_name8",
      "last_name": "last_name6",
      "email": "email8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 32,
      "uuid": "uuid4",
      "first_name": "first_name8",
      "last_name": "last_name6",
      "email": "email8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 32,
      "uuid": "uuid4",
      "first_name": "first_name8",
      "last_name": "last_name6",
      "email": "email8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "notes": [
    {
      "id": 230,
      "value": "value2",
      "created_at": "created_at2",
      "updated_at": "updated_at4",
      "deleted_at": "deleted_at8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 230,
      "value": "value2",
      "created_at": "created_at2",
      "updated_at": "updated_at4",
      "deleted_at": "deleted_at8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 230,
      "value": "value2",
      "created_at": "created_at2",
      "updated_at": "updated_at4",
      "deleted_at": "deleted_at8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

