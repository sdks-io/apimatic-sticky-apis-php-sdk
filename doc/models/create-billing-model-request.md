
# Create Billing Model Request

*This model accepts additional fields of type array.*

## Structure

`CreateBillingModelRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `frequencyTypeId` | `int` | Required | - | getFrequencyTypeId(): int | setFrequencyTypeId(int frequencyTypeId): void |
| `frequency` | `int` | Required | - | getFrequency(): int | setFrequency(int frequency): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Bill By Relative Day",
  "type_id": 5,
  "frequency_type_id": 1,
  "frequency": 2,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

