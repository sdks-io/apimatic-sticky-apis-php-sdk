
# Add Representment Request

*This model accepts additional fields of type array.*

## Structure

`AddRepresentmentRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `representments` | [`Representment[]`](../../doc/models/representment.md) | Required | - | getRepresentments(): array | setRepresentments(array representments): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "representments": [
    {
      "provider_transaction_id": "123abc",
      "provider_mid": "mid123",
      "provider_alias": "Alias",
      "gateway_id": 123,
      "order_id": "sticky orders_id",
      "reason_code": "21asc",
      "reason_category": "category",
      "case_number": "123abc",
      "posted_date_in": "2022-01-23",
      "transaction_date_in": "2022-01-22",
      "dispute_amount": 12,
      "first_name": "John",
      "last_name": "Doe",
      "billing_address_1": "123 Street",
      "billing_city": "Tampa",
      "billing_state": "Florida",
      "billing_zip": "33584",
      "currency": "USD",
      "ip_address": "255.255.255.255",
      "provider_status": "Created",
      "provider_verdict": "Accepted",
      "case_type": "Type",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

