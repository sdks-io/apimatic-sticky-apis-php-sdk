
# Option Create Update Line Item Custom Options Request

*This model accepts additional fields of type array.*

## Structure

`OptionCreateUpdateLineItemCustomOptionsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `value` | `string` | Required | - | getValue(): string | setValue(string value): void |
| `id` | `?int` | Optional | - | getId(): ?int | setId(?int id): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "x_key",
  "value": "3hdgcte83jdhac",
  "id": 90,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

