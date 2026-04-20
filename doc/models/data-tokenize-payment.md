
# Data Tokenize Payment

*This model accepts additional fields of type array.*

## Structure

`DataTokenizePayment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `token` | `string` | Required | - | getToken(): string | setToken(string token): void |
| `expiresAt` | `string` | Required | - | getExpiresAt(): string | setExpiresAt(string expiresAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "token": "4ac679e4-f955-11e8-a7e3-12f0b4779fbe",
  "expires_at": "2018-12-06 08:03:55",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

