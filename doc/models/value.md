
# Value

*This model accepts additional fields of type array.*

## Structure

`Value`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `optionId` | `int` | Required | - | getOptionId(): int | setOptionId(int optionId): void |
| `value` | `string` | Required | - | getValue(): string | setValue(string value): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "option_id": 0,
  "value": "0",
  "name": "Test 4f6640ae-fefc-11e9-bd0e-12f0b4779fbe",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

