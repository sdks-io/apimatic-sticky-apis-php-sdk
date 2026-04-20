
# Delete Promo Code Request

*This model accepts additional fields of type array.*

## Structure

`DeletePromoCodeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `string` | Required | - | getCode(): string | setCode(string code): void |
| `csrf` | `string` | Required | - | getCsrf(): string | setCsrf(string csrf): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "code": "Example code",
  "csrf": "{{csrf}}",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

