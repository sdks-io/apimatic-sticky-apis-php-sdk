
# Set Subscription Address Override Request

*This model accepts additional fields of type array.*

## Structure

`SetSubscriptionAddressOverrideRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `street` | `string` | Required | - | getStreet(): string | setStreet(string street): void |
| `city` | `string` | Required | - | getCity(): string | setCity(string city): void |
| `state` | `string` | Required | - | getState(): string | setState(string state): void |
| `zip` | `int` | Required | - | getZip(): int | setZip(int zip): void |
| `country` | `string` | Required | - | getCountry(): string | setCountry(string country): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "street": "560 W. Main",
  "city": "Chicago",
  "state": "IL",
  "zip": 12345,
  "country": "US",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

