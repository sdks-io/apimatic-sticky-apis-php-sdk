
# Global Fields Fields

*This model accepts additional fields of type array.*

## Structure

`GlobalFieldsFields`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `globalMonthlyCap` | `int` | Required | - | getGlobalMonthlyCap(): int | setGlobalMonthlyCap(int globalMonthlyCap): void |
| `customerServiceNumber` | `int` | Required | - | getCustomerServiceNumber(): int | setCustomerServiceNumber(int customerServiceNumber): void |
| `descriptor` | `string` | Required | - | getDescriptor(): string | setDescriptor(string descriptor): void |
| `merchantId` | `string` | Required | - | getMerchantId(): string | setMerchantId(string merchantId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "global_monthly_cap": 50000000,
  "customer_service_number": 213113,
  "descriptor": "desc",
  "merchant_id": "Merch123",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

