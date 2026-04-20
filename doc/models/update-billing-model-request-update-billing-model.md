
# Update Billing Model Request Update Billing Model

*This model accepts additional fields of type array.*

## Structure

`UpdateBillingModelRequestUpdateBillingModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `billingModelId` | `int` | Required | - | getBillingModelId(): int | setBillingModelId(int billingModelId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "billing_model_id": 5,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

