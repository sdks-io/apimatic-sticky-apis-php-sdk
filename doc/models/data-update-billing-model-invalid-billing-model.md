
# Data Update Billing Model Invalid Billing Model

*This model accepts additional fields of type array.*

## Structure

`DataUpdateBillingModelInvalidBillingModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `billingModelId` | `string[]` | Required | - | getBillingModelId(): array | setBillingModelId(array billingModelId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "billing_model_id": [
    "The selected billing model id is invalid."
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

