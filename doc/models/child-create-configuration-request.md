
# Child Create Configuration Request

*This model accepts additional fields of type array.*

## Structure

`ChildCreateConfigurationRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `billingModelId` | `int` | Required | - | getBillingModelId(): int | setBillingModelId(int billingModelId): void |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `defaultQuantity` | `int` | Required | - | getDefaultQuantity(): int | setDefaultQuantity(int defaultQuantity): void |
| `price` | `float` | Required | - | getPrice(): float | setPrice(float price): void |
| `trialProductId` | `int` | Required | - | getTrialProductId(): int | setTrialProductId(int trialProductId): void |
| `isUpsell` | `int` | Required | - | getIsUpsell(): int | setIsUpsell(int isUpsell): void |
| `stepNumber` | `int` | Required | - | getStepNumber(): int | setStepNumber(int stepNumber): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Dryer Sheets",
  "billing_model_id": 2,
  "product_id": 103,
  "default_quantity": 1,
  "price": 7.99,
  "trial_product_id": 0,
  "is_upsell": 1,
  "step_number": 3,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

