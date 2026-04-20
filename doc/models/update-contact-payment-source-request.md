
# Update Contact Payment Source Request

*This model accepts additional fields of type array.*

## Structure

`UpdateContactPaymentSourceRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `expiry` | `string` | Required | - | getExpiry(): string | setExpiry(string expiry): void |
| `isDefault` | `int` | Required | - | getIsDefault(): int | setIsDefault(int isDefault): void |
| `addressId` | `int` | Required | - | getAddressId(): int | setAddressId(int addressId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "expiry": "1125",
  "is_default": 0,
  "address_id": 2,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

