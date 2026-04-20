
# Get Shipping Methods

*This model accepts additional fields of type array.*

## Structure

`GetShippingMethods`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetShippingMethods[]`](../../doc/models/data-get-shipping-methods.md) | Required | - | getData(): array | setData(array data): void |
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
  "status": "status6",
  "current_page": 2,
  "data": [
    {
      "freight_code": "",
      "threshold_amount": "threshold_amount8",
      "threshold_charge_amount": "threshold_charge_amount4",
      "id": 2,
      "name": "Shipping 1",
      "description": "fixed_shipping",
      "amount_trial": "0",
      "amount_recurring": "0",
      "type": {
        "id": 1,
        "name": "First Class Mail",
        "code": "FIRST",
        "created_at": {
          "date": "2021-03-07 21:08:28",
          "timezone_type": 3,
          "timezone": "America/New_York",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updated_at": "updated_at6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "service_code": "N/A",
      "created_at": {
        "date": "2021-03-12 14:32:48",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updated_at": {
        "date": "2021-10-06 15:14:02",
        "timezone_type": 3,
        "timezone": "America/New_York",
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
  "first_page_url": "first_page_url2",
  "from": 156,
  "last_page": 16,
  "last_page_url": "last_page_url2",
  "next_page_url": "next_page_url4",
  "path": "path8",
  "per_page": 20,
  "prev_page_url": "prev_page_url2",
  "to": 76,
  "total": 88,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

