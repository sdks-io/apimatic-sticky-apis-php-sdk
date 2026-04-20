
# Get Products

*This model accepts additional fields of type array.*

## Structure

`GetProducts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetProducts[]`](../../doc/models/data-get-products.md) | Required | - | getData(): array | setData(array data): void |
| `firstPageUrl` | `string` | Required | - | getFirstPageUrl(): string | setFirstPageUrl(string firstPageUrl): void |
| `from` | `int` | Required | - | getFrom(): int | setFrom(int from): void |
| `lastPage` | `int` | Required | - | getLastPage(): int | setLastPage(int lastPage): void |
| `lastPageUrl` | `string` | Required | - | getLastPageUrl(): string | setLastPageUrl(string lastPageUrl): void |
| `nextPageUrl` | `string` | Required | - | getNextPageUrl(): string | setNextPageUrl(string nextPageUrl): void |
| `path` | `string` | Required | - | getPath(): string | setPath(string path): void |
| `perPage` | `int` | Required | - | getPerPage(): int | setPerPage(int perPage): void |
| `prevPageUrl` | `?string` | Required | - | getPrevPageUrl(): ?string | setPrevPageUrl(?string prevPageUrl): void |
| `to` | `int` | Required | - | getTo(): int | setTo(int to): void |
| `total` | `int` | Required | - | getTotal(): int | setTotal(int total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "status8",
  "current_page": 186,
  "data": [
    {
      "is_trial_product": 0,
      "is_shippable": 1,
      "tax_code": "tax_code8",
      "is_licensed": 0,
      "id": 1,
      "name": "Cuban Blend 1",
      "description": "TEST",
      "sku": "CUBAN1",
      "price": "24.9900",
      "weight": 16,
      "declared_value": "0.00",
      "restocking_fee": "2.00",
      "cost_of_goods": "1.00",
      "max_quantity": 100,
      "created_at": {
        "date": "2021-01-22 11:46:20",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updated_at": {
        "date": "date8",
        "timezone_type": 26,
        "timezone": "timezone4",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "custom_fields": [],
      "vertical": {
        "id": 7,
        "name": "Diet",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "category_id": 5,
      "category": {
        "id": 5,
        "name": "Cuban Coffee",
        "description": "All of our cuban coffee products",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "is_variant_enabled": 0,
      "legacy_subscription": {
        "next_product_id": 0,
        "type": 0,
        "type_name": "type_name2",
        "cycle": 0,
        "week": "week8",
        "week_name": "week_name2",
        "day": "day0",
        "day_name": "day_name2",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "images": [],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "first_page_url2",
  "from": 228,
  "last_page": 200,
  "last_page_url": "last_page_url6",
  "next_page_url": "next_page_url8",
  "path": "path4",
  "per_page": 92,
  "prev_page_url": "prev_page_url8",
  "to": 148,
  "total": 160,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

