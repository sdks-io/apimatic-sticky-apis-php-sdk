
# Fee Fields

*This model accepts additional fields of type array.*

## Structure

`FeeFields`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `mastercard` | `int` | Required | - | getMastercard(): int | setMastercard(int mastercard): void |
| `discover` | `int` | Required | - | getDiscover(): int | setDiscover(int discover): void |
| `americanExpress` | `int` | Required | - | getAmericanExpress(): int | setAmericanExpress(int americanExpress): void |
| `visa` | `int` | Required | - | getVisa(): int | setVisa(int visa): void |
| `other` | `int` | Required | - | getOther(): int | setOther(int other): void |
| `batchFee` | `int` | Required | - | getBatchFee(): int | setBatchFee(int batchFee): void |
| `monthlyFee` | `int` | Required | - | getMonthlyFee(): int | setMonthlyFee(int monthlyFee): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "mastercard": 0,
  "discover": 0,
  "american_express": 0,
  "visa": 100,
  "other": 0,
  "batch_fee": 0,
  "monthly_fee": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

