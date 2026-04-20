
# Promo Code Data

*This model accepts additional fields of type array.*

## Structure

`PromoCodeData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `code` | `string` | Required | - | getCode(): string | setCode(string code): void |
| `useCount` | `int` | Required | - | getUseCount(): int | setUseCount(int useCount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 2,
  "code": "2DOLLAR",
  "use_count": 3,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

