
# Location

*This model accepts additional fields of type array.*

## Structure

`Location`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `state` | `string` | Required | - | getState(): string | setState(string state): void |
| `country` | `string` | Required | - | getCountry(): string | setCountry(string country): void |
| `postalCode` | `int` | Required | - | getPostalCode(): int | setPostalCode(int postalCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "state": "FL",
  "country": "US",
  "postal_code": 33625,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

