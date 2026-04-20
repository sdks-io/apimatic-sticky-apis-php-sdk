
# Stop with Cancellation Reason

*This model accepts additional fields of type array.*

## Structure

`StopWithCancellationReason`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cancellationId` | `int` | Required | - | getCancellationId(): int | setCancellationId(int cancellationId): void |
| `cancellationReason` | `string` | Required | - | getCancellationReason(): string | setCancellationReason(string cancellationReason): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "cancellation_id": 3,
  "cancellation_reason": "this the customer's cancellation reason",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

