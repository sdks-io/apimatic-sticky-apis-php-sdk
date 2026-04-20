
# Create Shipping Method Request

*This model accepts additional fields of type array.*

## Structure

`CreateShippingMethodRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `serviceCode` | `string` | Required | - | getServiceCode(): string | setServiceCode(string serviceCode): void |
| `freightCode` | `string` | Required | - | getFreightCode(): string | setFreightCode(string freightCode): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `amountTrial` | `int` | Required | - | getAmountTrial(): int | setAmountTrial(int amountTrial): void |
| `amountRecurring` | `int` | Required | - | getAmountRecurring(): int | setAmountRecurring(int amountRecurring): void |
| `thresholdAmount` | `float` | Required | - | getThresholdAmount(): float | setThresholdAmount(float thresholdAmount): void |
| `thresholdChargeAmount` | `float` | Required | - | getThresholdChargeAmount(): float | setThresholdChargeAmount(float thresholdChargeAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Shipping API",
  "type_id": 1,
  "service_code": "ABC",
  "freight_code": "ADCFD",
  "description": "Test Shipping API",
  "amount_trial": 10,
  "amount_recurring": 200,
  "threshold_amount": 50.02,
  "threshold_charge_amount": 50.02,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

