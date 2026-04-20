
# Global Fields

*This model accepts additional fields of type array.*

## Structure

`GlobalFields`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cancellationUrl` | `string` | Required | - | getCancellationUrl(): string | setCancellationUrl(string cancellationUrl): void |
| `chargebackFee` | `int` | Required | - | getChargebackFee(): int | setChargebackFee(int chargebackFee): void |
| `customerServiceEmail` | `string` | Required | - | getCustomerServiceEmail(): string | setCustomerServiceEmail(string customerServiceEmail): void |
| `customerServiceEmailFrom` | `string` | Required | - | getCustomerServiceEmailFrom(): string | setCustomerServiceEmailFrom(string customerServiceEmailFrom): void |
| `customerServiceNumber` | `int` | Required | - | getCustomerServiceNumber(): int | setCustomerServiceNumber(int customerServiceNumber): void |
| `cvv` | `int` | Required | - | getCvv(): int | setCvv(int cvv): void |
| `descriptor` | `string` | Required | - | getDescriptor(): string | setDescriptor(string descriptor): void |
| `globalMonthlyCap` | `int` | Required | - | getGlobalMonthlyCap(): int | setGlobalMonthlyCap(int globalMonthlyCap): void |
| `merchantId` | `string` | Required | - | getMerchantId(): string | setMerchantId(string merchantId): void |
| `reservePercent` | `int` | Required | - | getReservePercent(): int | setReservePercent(int reservePercent): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "cancellation_url": "https://test.com/cancel",
  "chargeback_fee": 0,
  "customer_service_email": "test@foo.com",
  "customer_service_email_from": "",
  "customer_service_number": 213113,
  "cvv": 65,
  "descriptor": "desc",
  "global_monthly_cap": 50000000,
  "merchant_id": "Merch123",
  "reserve_percent": 60,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

