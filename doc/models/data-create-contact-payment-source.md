
# Data Create Contact Payment Source

*This model accepts additional fields of type array.*

## Structure

`DataCreateContactPaymentSource`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isDefault` | `int` | Required | - | getIsDefault(): int | setIsDefault(int isDefault): void |
| `alias` | `string` | Required | - | getAlias(): string | setAlias(string alias): void |
| `expiry` | `string` | Required | - | getExpiry(): string | setExpiry(string expiry): void |
| `first6` | `string` | Required | - | getFirst6(): string | setFirst6(string first6): void |
| `last4` | `string` | Required | - | getLast4(): string | setLast4(string last4): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `address` | [`AddressData`](../../doc/models/address-data.md) | Required | - | getAddress(): AddressData | setAddress(AddressData address): void |
| `paymentType` | [`PaymentType`](../../doc/models/payment-type.md) | Required | - | getPaymentType(): PaymentType | setPaymentType(PaymentType paymentType): void |
| `paymentMethod` | [`PaymentMethodData`](../../doc/models/payment-method-data.md) | Required | - | getPaymentMethod(): PaymentMethodData | setPaymentMethod(PaymentMethodData paymentMethod): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | `?string` | Required | - | getUpdator(): ?string | setUpdator(?string updator): void |
| `expiryMonth` | `string` | Required | - | getExpiryMonth(): string | setExpiryMonth(string expiryMonth): void |
| `expiryYear` | `string` | Required | - | getExpiryYear(): string | setExpiryYear(string expiryYear): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_default": 1,
  "alias": "My entry",
  "expiry": "1125",
  "first_6": "400009",
  "last_4": "2169",
  "updated_at": "2019-07-19 13:36:57",
  "created_at": "2019-07-19 13:36:57",
  "id": 41,
  "address": {
    "id": 7,
    "first_name": "Rodger",
    "last_name": "Heaney",
    "email": "wwright@limelightcrm.com",
    "phone": "619-319-0487",
    "phone_key": "6193190487",
    "street": "1917 Juston Garden Mount",
    "street_2": "street_20",
    "city": "Eraport",
    "state": "OK",
    "zip": "10839-7197",
    "is_default": 0,
    "created_at": "2019-06-26 10:24:27",
    "updated_at": "2019-06-26 10:25:56",
    "deleted_at": "deleted_at4",
    "country": "US",
    "creator": {
      "department_id": 3,
      "id": 2,
      "is_active": 1,
      "name": "Senior Developer",
      "email": "no-reply@limelightcrm.com",
      "call_center_provider_id": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updator": "updator2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "payment_type": {
    "id": 1,
    "name": "credit_card",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "payment_method": {
    "id": 78,
    "name": "visa",
    "description": "Visa",
    "is_cc_brand": 1,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "creator": {
    "department_id": 3,
    "id": 2,
    "is_active": 1,
    "name": "Senior Developer",
    "email": "no-reply@limelightcrm.com",
    "call_center_provider_id": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updator": "updator0",
  "expiry_month": "11",
  "expiry_year": "25",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

