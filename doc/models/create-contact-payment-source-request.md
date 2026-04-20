
# Create Contact Payment Source Request

*This model accepts additional fields of type array.*

## Structure

`CreateContactPaymentSourceRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `alias` | `string` | Required | - | getAlias(): string | setAlias(string alias): void |
| `accountNumber` | `string` | Required | - | getAccountNumber(): string | setAccountNumber(string accountNumber): void |
| `expiry` | `string` | Required | - | getExpiry(): string | setExpiry(string expiry): void |
| `isDefault` | `int` | Required | - | getIsDefault(): int | setIsDefault(int isDefault): void |
| `paymentTypeId` | `int` | Required | - | getPaymentTypeId(): int | setPaymentTypeId(int paymentTypeId): void |
| `addressId` | `int` | Required | - | getAddressId(): int | setAddressId(int addressId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "alias": "My entry",
  "account_number": "4000094587032169",
  "expiry": "1125",
  "is_default": 1,
  "payment_type_id": 1,
  "address_id": 7,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

