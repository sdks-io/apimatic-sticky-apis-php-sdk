
# Update Warehouse Request

*This model accepts additional fields of type array.*

## Structure

`UpdateWarehouseRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `address1` | `string` | Required | - | getAddress1(): string | setAddress1(string address1): void |
| `address2` | `string` | Required | - | getAddress2(): string | setAddress2(string address2): void |
| `city` | `string` | Required | - | getCity(): string | setCity(string city): void |
| `state` | `string` | Required | - | getState(): string | setState(string state): void |
| `zip` | `string` | Required | - | getZip(): string | setZip(string zip): void |
| `countryId` | `int` | Required | - | getCountryId(): int | setCountryId(int countryId): void |
| `active` | `int` | Required | - | getActive(): int | setActive(int active): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Test Warehouse Name-New",
  "description": "testdescriptionNew",
  "address_1": "1234 main new str",
  "address_2": "new suite3",
  "city": "NOrlando",
  "state": "FLU",
  "zip": "32821",
  "country_id": 223,
  "active": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

