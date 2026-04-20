
# Search Created At

*This model accepts additional fields of type array.*

## Structure

`SearchCreatedAt`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `start` | `string` | Required | - | getStart(): string | setStart(string start): void |
| `end` | `string` | Required | - | getEnd(): string | setEnd(string end): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "start": "2018-12-07",
  "end": "2018-12-07",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

