
# Tax

*This model accepts additional fields of type array.*

## Structure

`Tax`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `pct` | `string` | Required | - | getPct(): string | setPct(string pct): void |
| `total` | `string` | Required | - | getTotal(): string | setTotal(string total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "pct": "9.75",
  "total": "3.57",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

