
# Billing Shipping Tax Location

*This model accepts additional fields of type array.*

## Structure

`BillingShippingTaxLocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataBillingShippingTaxLocation`](../../doc/models/data-billing-shipping-tax-location.md) | Required | - | getData(): DataBillingShippingTaxLocation | setData(DataBillingShippingTaxLocation data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "total": "40.17",
    "subtotal": "30.60",
    "line_items": [
      {
        "id": "4",
        "name": "Adding Example Product",
        "qty": 1,
        "base_price": "40.00",
        "unit_price": "30.60",
        "product_price": "40.00",
        "variant_price": "40.00",
        "total": "30.60",
        "is_taxable": true,
        "is_shippable": true,
        "is_prepaid": false,
        "variant_id": 0,
        "discount": {
          "percent": 15,
          "total": 9.399999999999999,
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
    "shipping": "6.00",
    "tax": {
      "pct": "9.75",
      "total": "3.57",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "discounts": [
      {
        "type": "subscription",
        "product_id": "4",
        "total": 9.399999999999999,
        "code": "code2",
        "valid": false,
        "error": "error8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "type": "volume_discount",
        "code": "code2",
        "valid": true,
        "error": "error8",
        "total": 3.4,
        "product_id": "product_id0",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

