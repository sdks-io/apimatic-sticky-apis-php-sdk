
# Tokenize Payment Request

*This model accepts additional fields of type array.*

## Structure

`TokenizePaymentRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cardNumber` | `string` | Required | - | getCardNumber(): string | setCardNumber(string cardNumber): void |
| `cvv` | `string` | Required | - | getCvv(): string | setCvv(string cvv): void |
| `expiry` | `string` | Required | - | getExpiry(): string | setExpiry(string expiry): void |
| `brand` | `string` | Required | - | getBrand(): string | setBrand(string brand): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "card_number": "1312332123424212",
  "cvv": "123",
  "expiry": "10-2020",
  "brand": "visa",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

