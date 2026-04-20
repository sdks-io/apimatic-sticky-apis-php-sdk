
# Alternative Payment

*This model accepts additional fields of type array.*

## Structure

`AlternativePayment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `provider` | [`Provider`](../../doc/models/provider.md) | Required | - | getProvider(): Provider | setProvider(Provider provider): void |
| `paymentMethod` | `string` | Required | - | getPaymentMethod(): string | setPaymentMethod(string paymentMethod): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "provider": {
    "account_id": 179,
    "id": 24,
    "alias": "Amazon Pay",
    "account_name": "Amazon Pay",
    "currency": {
      "title": "US Dollar",
      "code": "USD",
      "symbol_left": "$",
      "symbol_right": "",
      "decimal_point": ".",
      "thousands_point": ",",
      "decimal_places": 2,
      "html_entity_name": "$",
      "id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "payment_method": "amazonpay",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

