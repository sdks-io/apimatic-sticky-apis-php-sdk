
# Recurring

*This model accepts additional fields of type array.*

## Structure

`Recurring`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `terminatingCycleTypeId` | `int` | Required | - | getTerminatingCycleTypeId(): int | setTerminatingCycleTypeId(int terminatingCycleTypeId): void |
| `cycleTypeId` | `int` | Required | - | getCycleTypeId(): int | setCycleTypeId(int cycleTypeId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "terminating_cycle_type_id": 5,
  "cycle_type_id": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

