
# Issue Subscription Credit Request

*This model accepts additional fields of type array.*

## Structure

`IssueSubscriptionCreditRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `creditAmount` | `int` | Required | - | getCreditAmount(): int | setCreditAmount(int creditAmount): void |
| `creditAction` | `string` | Required | - | getCreditAction(): string | setCreditAction(string creditAction): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "credit_amount": 15,
  "credit_action": "replace",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

