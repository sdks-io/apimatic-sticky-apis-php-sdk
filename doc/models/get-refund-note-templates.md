
# Get Refund Note Templates

*This model accepts additional fields of type array.*

## Structure

`GetRefundNoteTemplates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetRefundNoteTemplates[]`](../../doc/models/data-get-refund-note-templates.md) | Required | - | getData(): array | setData(array data): void |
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
      "id": 2,
      "name": "Damaged product",
      "is_global": 1,
      "is_editable": 0,
      "campaigns": [],
      "content": "Damaged product",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 5,
      "name": "I have too many",
      "is_global": 1,
      "is_editable": 1,
      "campaigns": [],
      "content": "Customer has too many of the items at their house.",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 10,
      "name": "test note - EH",
      "is_global": 0,
      "is_editable": 1,
      "campaigns": [
        158
      ],
      "content": "customer does not want product going forward",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 12,
      "name": "Mitigate CBs",
      "is_global": 1,
      "is_editable": 0,
      "campaigns": [],
      "content": "Aventus test",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/refund?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/refund?page=1",
  "next_page_url": "next_page_url0",
  "path": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/refund",
  "per_page": 100,
  "prev_page_url": "prev_page_url6",
  "to": 4,
  "total": 4,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

