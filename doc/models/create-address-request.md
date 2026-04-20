
# Create Address Request

*This model accepts additional fields of type array.*

## Structure

`CreateAddressRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `email` | `string` | Required | - | getEmail(): string | setEmail(string email): void |
| `phone` | `string` | Required | - | getPhone(): string | setPhone(string phone): void |
| `street` | `string` | Required | - | getStreet(): string | setStreet(string street): void |
| `street2` | `string` | Required | - | getStreet2(): string | setStreet2(string street2): void |
| `city` | `string` | Required | - | getCity(): string | setCity(string city): void |
| `state` | `string` | Required | - | getState(): string | setState(string state): void |
| `zip` | `string` | Required | - | getZip(): string | setZip(string zip): void |
| `countryId` | `int` | Required | - | getCountryId(): int | setCountryId(int countryId): void |
| `firstName` | `string` | Required | - | getFirstName(): string | setFirstName(string firstName): void |
| `lastName` | `string` | Required | - | getLastName(): string | setLastName(string lastName): void |
| `isDefault` | `int` | Required | - | getIsDefault(): int | setIsDefault(int isDefault): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "email": "testing@test.com",
  "phone": "(639)470-8509",
  "street": "123 Main St",
  "street_2": "Apt 111",
  "city": "Hudsonton",
  "state": "CT",
  "zip": "00502",
  "country_id": 223,
  "first_name": "Delphine",
  "last_name": "Conn",
  "is_default": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

