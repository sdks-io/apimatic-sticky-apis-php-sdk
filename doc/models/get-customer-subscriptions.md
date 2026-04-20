
# Get Customer Subscriptions

*This model accepts additional fields of type array.*

## Structure

`GetCustomerSubscriptions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetCustomerSubscriptions[]`](../../doc/models/data-get-customer-subscriptions.md) | Required | - | getData(): array | setData(array data): void |
| `firstPageUrl` | `string` | Required | - | getFirstPageUrl(): string | setFirstPageUrl(string firstPageUrl): void |
| `from` | `int` | Required | - | getFrom(): int | setFrom(int from): void |
| `lastPage` | `int` | Required | - | getLastPage(): int | setLastPage(int lastPage): void |
| `lastPageUrl` | `string` | Required | - | getLastPageUrl(): string | setLastPageUrl(string lastPageUrl): void |
| `nextPageUrl` | `?string` | Required | - | getNextPageUrl(): ?string | setNextPageUrl(?string nextPageUrl): void |
| `path` | `string` | Required | - | getPath(): string | setPath(string path): void |
| `perPage` | `int` | Required | - | getPerPage(): int | setPerPage(int perPage): void |
| `prevPageUrl` | `?string` | Required | - | getPrevPageUrl(): ?string | setPrevPageUrl(?string prevPageUrl): void |
| `to` | `int` | Required | - | getTo(): int | setTo(int to): void |
| `total` | `int` | Required | - | getTotal(): int | setTotal(int total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "status0",
  "current_page": 44,
  "data": [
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
  ],
  "first_page_url": "first_page_url6",
  "from": 114,
  "last_page": 58,
  "last_page_url": "last_page_url2",
  "next_page_url": "next_page_url0",
  "path": "path2",
  "per_page": 234,
  "prev_page_url": "prev_page_url6",
  "to": 222,
  "total": 210,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

