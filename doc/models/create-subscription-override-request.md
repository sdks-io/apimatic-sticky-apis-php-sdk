
# Create Subscription Override Request

*This model accepts additional fields of type array.*

## Structure

`CreateSubscriptionOverrideRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `addressId` | `int` | Required | - | getAddressId(): int | setAddressId(int addressId): void |
| `contactPaymentSourceId` | `int` | Required | - | getContactPaymentSourceId(): int | setContactPaymentSourceId(int contactPaymentSourceId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "address_id": 1,
  "contact_payment_source_id": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

