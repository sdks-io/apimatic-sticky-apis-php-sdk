
# Get Payment Methods with Search

*This model accepts additional fields of type array.*

## Structure

`GetPaymentMethodsWithSearch`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetPaymentMethodsWithSearch[]`](../../doc/models/data-get-payment-methods-with-search.md) | Required | - | getData(): array | setData(array data): void |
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
  "status": "SUCCESS",
  "current_page": 1,
  "data": [
    {
      "id": 3,
      "name": "amex",
      "description": "American Express",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 6,
      "name": "aura",
      "description": "Aura",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 38,
      "name": "diners",
      "description": "Diners",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 40,
      "name": "discover",
      "description": "Discover",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 50,
      "name": "hipercard",
      "description": "Hipercard",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 54,
      "name": "maestro",
      "description": "Maestro",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 55,
      "name": "master",
      "description": "Master Card",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 66,
      "name": "redecard_webs_master",
      "description": "Redecard Webservice Mastercard",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 67,
      "name": "redecard_webs_visa",
      "description": "Redecard Webservice Visa",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 71,
      "name": "solo",
      "description": "Solo",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 72,
      "name": "switch",
      "description": "Switch",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 78,
      "name": "visa",
      "description": "Visa",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 79,
      "name": "jcb",
      "description": "JCB",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "https://dnvbdemo.sticky.io/api/v2/payments/methods?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "https://dnvbdemo.sticky.io/api/v2/payments/methods?page=1",
  "next_page_url": "next_page_url4",
  "path": "https://dnvbdemo.sticky.io/api/v2/payments/methods",
  "per_page": 100,
  "prev_page_url": "prev_page_url2",
  "to": 13,
  "total": 13,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

