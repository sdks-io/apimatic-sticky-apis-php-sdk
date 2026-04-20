
# Create Contact Payment Source

*This model accepts additional fields of type array.*

## Structure

`CreateContactPaymentSource`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataCreateContactPaymentSource`](../../doc/models/data-create-contact-payment-source.md) | Required | - | getData(): DataCreateContactPaymentSource | setData(DataCreateContactPaymentSource data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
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
    "updator": "updator6",
    "expiry_month": "11",
    "expiry_year": "25",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

