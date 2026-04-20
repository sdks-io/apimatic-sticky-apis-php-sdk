
# Data Get Countries

*This model accepts additional fields of type array.*

## Structure

`DataGetCountries`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isoNumeric` | `int` | Required | - | getIsoNumeric(): int | setIsoNumeric(int isoNumeric): void |
| `callingCode` | `string` | Required | - | getCallingCode(): string | setCallingCode(string callingCode): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `iso2` | `string` | Required | - | getIso2(): string | setIso2(string iso2): void |
| `iso3` | `string` | Required | - | getIso3(): string | setIso3(string iso3): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "iso_numeric": 4,
  "calling_code": "93",
  "id": 1,
  "name": "Afghanistan",
  "iso_2": "AF",
  "iso_3": "AFG",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

