
# Update Profile Request

*This model accepts additional fields of type array.*

## Structure

`UpdateProfileRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `alias` | `string` | Required | - | getAlias(): string | setAlias(string alias): void |
| `currency` | `int` | Required | - | getCurrency(): int | setCurrency(int currency): void |
| `fields` | [`FieldsUpdateProfileRequest`](../../doc/models/fields-update-profile-request.md) | Required | - | getFields(): FieldsUpdateProfileRequest | setFields(FieldsUpdateProfileRequest fields): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "alias": "Test capture api",
  "currency": 1,
  "fields": {
    "global_fields": {
      "global_monthly_cap": 50000000,
      "customer_service_number": 213113,
      "descriptor": "desc",
      "merchant_id": "Merch123",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "account_fields": {
      "signature_key": "7FFC9EUIS787HKS008978721C68353ECC2306D79A2B74B7D9029FB7AC72687DA38BBDACA27F7D101508AE7CE2FB65A8C3325781403EC527",
      "void_pre_auth": 0,
      "use_pre_auth_filter": 0,
      "trans_key": "12312dasdvVVV",
      "test_mode": 1,
      "capture_on_shipment": 1,
      "api_login": "123123adNN",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "fee_fields": {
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
    },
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

