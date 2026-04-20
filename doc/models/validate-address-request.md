
# Validate Address Request

*This model accepts additional fields of type array.*

## Structure

`ValidateAddressRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `profileId` | `int` | Required | - | getProfileId(): int | setProfileId(int profileId): void |
| `firstName` | `string` | Required | - | getFirstName(): string | setFirstName(string firstName): void |
| `lastName` | `string` | Required | - | getLastName(): string | setLastName(string lastName): void |
| `street` | `string` | Required | - | getStreet(): string | setStreet(string street): void |
| `street2` | `string` | Required | - | getStreet2(): string | setStreet2(string street2): void |
| `city` | `string` | Required | - | getCity(): string | setCity(string city): void |
| `state` | `string` | Required | - | getState(): string | setState(string state): void |
| `zip` | `string` | Required | - | getZip(): string | setZip(string zip): void |
| `countryId` | `int` | Required | - | getCountryId(): int | setCountryId(int countryId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "profile_id": 234,
  "first_name": "John",
  "last_name": "Doe",
  "street": "Rua Padre Antonio D'Angelo 121",
  "street_2": "Casa Verde",
  "city": "Sao Paulo",
  "state": "SP",
  "zip": "02516",
  "country_id": 30,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

