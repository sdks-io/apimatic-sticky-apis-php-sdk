
# Data Tokenize Api Credentials

*This model accepts additional fields of type array.*

## Structure

`DataTokenizeApiCredentials`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `token` | `string` | Required | - | getToken(): string | setToken(string token): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "token": "3365a176-fed9-11e8-a7e3-12f0b4779fbe",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

