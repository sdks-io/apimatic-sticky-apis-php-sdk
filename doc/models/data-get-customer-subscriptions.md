
# Data Get Customer Subscriptions

*This model accepts additional fields of type array.*

## Structure

`DataGetCustomerSubscriptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `string` | Required | - | getId(): string | setId(string id): void |
| `orderId` | `int` | Required | - | getOrderId(): int | setOrderId(int orderId): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `isRecurring` | `int` | Required | - | getIsRecurring(): int | setIsRecurring(int isRecurring): void |
| `recurAt` | `string` | Required | - | getRecurAt(): string | setRecurAt(string recurAt): void |
| `depth` | `int` | Required | - | getDepth(): int | setDepth(int depth): void |
| `forecastedRevenue` | `string` | Required | - | getForecastedRevenue(): string | setForecastedRevenue(string forecastedRevenue): void |
| `credit` | `string` | Required | - | getCredit(): string | setCredit(string credit): void |
| `product` | [`ProductData1`](../../doc/models/product-data-1.md) | Required | - | getProduct(): ProductData1 | setProduct(ProductData1 product): void |
| `nextProduct` | [`NextProduct`](../../doc/models/next-product.md) | Required | - | getNextProduct(): NextProduct | setNextProduct(NextProduct nextProduct): void |
| `shipping` | [`Shipping`](../../doc/models/shipping.md) | Required | - | getShipping(): Shipping | setShipping(Shipping shipping): void |
| `discounts` | [`Discounts`](../../doc/models/discounts.md) | Required | - | getDiscounts(): Discounts | setDiscounts(Discounts discounts): void |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `billingModel` | [`BillingModelData`](../../doc/models/billing-model-data.md) | Required | - | getBillingModel(): BillingModelData | setBillingModel(BillingModelData billingModel): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": "e3f74179f904885e076eafc7079fe136",
  "order_id": 10043,
  "created_at": "2020-06-17 11:59:40",
  "is_recurring": 1,
  "recur_at": "2020-06-24",
  "depth": 1,
  "forecasted_revenue": "30.00",
  "credit": "0.00",
  "product": {
    "id": 12,
    "variant_id": 0,
    "name": "Lipstick",
    "quantity": 1,
    "children": [],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "next_product": {
    "id": 12,
    "name": "Lipstick",
    "quantity": 1,
    "children": [],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "shipping": {
    "first_name": "Multiple",
    "last_name": "Products",
    "address": "123 Product Rd",
    "address2": "504",
    "city": "Tampa",
    "state": "FL",
    "zip": "33607",
    "country": "United States",
    "country_iso2": "US",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "discounts": {
    "flat_amount": "0.00",
    "percent": 0,
    "prepaid": "0.00",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "status": "active",
  "billing_model": {
    "id": 3,
    "name": "Every 7 Days",
    "expire_cycles": 0,
    "buffer_days": 0,
    "created_at": {
      "date": "2019-04-29 15:14:41",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "updated_at": {
      "date": "2019-05-14 14:30:09",
      "timezone_type": 3,
      "timezone": "America/New_York",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "is_archived": 0,
    "is_preserve_quantity": 1,
    "is_default": "is_default6",
    "week": 0,
    "day": 0,
    "days": 7,
    "date": 7,
    "dates": [],
    "description": "Bills every 7 days",
    "type": {
      "id": 1,
      "name": "Bill by cycle",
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

