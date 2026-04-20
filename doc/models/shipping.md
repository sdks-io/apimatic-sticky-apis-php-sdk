
# Shipping

*This model accepts additional fields of type array.*

## Structure

`Shipping`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstName` | `string` | Required | - | getFirstName(): string | setFirstName(string firstName): void |
| `lastName` | `string` | Required | - | getLastName(): string | setLastName(string lastName): void |
| `address` | `string` | Required | - | getAddress(): string | setAddress(string address): void |
| `address2` | `string` | Required | - | getAddress2(): string | setAddress2(string address2): void |
| `city` | `string` | Required | - | getCity(): string | setCity(string city): void |
| `state` | `string` | Required | - | getState(): string | setState(string state): void |
| `zip` | `string` | Required | - | getZip(): string | setZip(string zip): void |
| `country` | `string` | Required | - | getCountry(): string | setCountry(string country): void |
| `countryIso2` | `string` | Required | - | getCountryIso2(): string | setCountryIso2(string countryIso2): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "first_name": "Multiple",
  "last_name": "Products",
  "address": "123 Product Rd",
  "address2": "504",
  "city": "Tampa",
  "state": "FL",
  "zip": "33607",
  "country": "United States",
  "country_iso2": "US",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

