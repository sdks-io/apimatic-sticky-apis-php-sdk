
# Get Categories

*This model accepts additional fields of type array.*

## Structure

`GetCategories`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetCategories[]`](../../doc/models/data-get-categories.md) | Required | - | getData(): array | setData(array data): void |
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
  "status": "SUCCESS",
  "current_page": 1,
  "data": [
    {
      "id": 5,
      "name": "Cuban Coffee",
      "description": "All of our cuban coffee products",
      "product_count": 4,
      "created_by": "sticky.io",
      "updated_by": "updated_by4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 6,
      "name": "Jamaican Coffee",
      "description": "Coffee from Jamaica",
      "product_count": 0,
      "created_by": "sticky.io",
      "updated_by": "updated_by4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 7,
      "name": "Mexican Coffee",
      "description": "Coffee from mexico",
      "product_count": 0,
      "created_by": "sticky.io",
      "updated_by": "updated_by4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "http://dnvbdemo.sticky.io/api/v2/categories?page=1",
  "from": 1,
  "last_page": 2,
  "last_page_url": "http://dnvbdemo.sticky.io/api/v2/categories?page=2",
  "next_page_url": "http://dnvbdemo.sticky.io/api/v2/categories?page=2",
  "path": "http://dnvbdemo.sticky.io/api/v2/categories",
  "per_page": 15,
  "prev_page_url": "prev_page_url2",
  "to": 15,
  "total": 19,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

