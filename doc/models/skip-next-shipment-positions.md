
# Skip Next Shipment Positions

*This model accepts additional fields of type array.*

## Structure

`SkipNextShipmentPositions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataSkipNextShipmentPositions[]`](../../doc/models/data-skip-next-shipment-positions.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "status6",
  "data": [
    {
      "id": 10,
      "collection_offer_id": 6,
      "product_id": 34,
      "product_unit_price": "12.99",
      "product_qty": 3,
      "position_id": 4,
      "is_locked": 0,
      "updated_at": "2022-11-16T21:12:57.000000Z",
      "created_at": "2022-08-18T19:38:10.000000Z",
      "deleted_at": "deleted_at8",
      "product": {
        "is_trial_product": 0,
        "is_shippable": 1,
        "tax_code": "tax_code8",
        "is_licensed": 0,
        "product_group_attributes": "product_group_attributes6",
        "disable_product_swap": "disable_product_swap4",
        "id": 34,
        "name": "Denys Product 13",
        "description": "Denys Product 13",
        "sku": "WWW-13",
        "price": "16.9900",
        "weight": 0,
        "declared_value": "0.00",
        "restocking_fee": "0.00",
        "cost_of_goods": "0.00",
        "max_quantity": 100,
        "created_at": {
          "date": "2021-11-04 11:59:42",
          "timezone_type": 3,
          "timezone": "America/New_York",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updated_at": {
          "date": "2023-03-15 09:01:11",
          "timezone_type": 3,
          "timezone": "America/New_York",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "custom_fields": [
          {
            "id": 9,
            "field_type_id": 1,
            "name": "BC Product ID",
            "token_key": "bc_product_id",
            "is_multi": 0,
            "type_id": 3,
            "values": [
              {
                "option_id": 0,
                "value": "113",
                "name": "BC Product ID"
              }
            ],
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          }
        ],
        "vertical": [],
        "category_id": 1,
        "category": {
          "id": 1,
          "name": "Food",
          "description": "Food Category",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "is_bundle": 0,
        "is_custom_bundle": 0,
        "is_variant_enabled": 0,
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
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

