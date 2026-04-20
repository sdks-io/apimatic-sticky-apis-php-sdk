
# Update Billing Model Invalid Billing Model Exception

*This model accepts additional fields of type array.*

## Structure

`UpdateBillingModelInvalidBillingModelException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `message` | `string` | Required | - | getMessage(): string | setMessage(string message): void |
| `data` | [`DataUpdateBillingModelInvalidBillingModel`](../../doc/models/data-update-billing-model-invalid-billing-model.md) | Required | - | getData(): DataUpdateBillingModelInvalidBillingModel | setData(DataUpdateBillingModelInvalidBillingModel data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "FAILURE",
  "message": "Invalid Request",
  "data": {
    "billing_model_id": [
      "The selected billing model id is invalid."
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

