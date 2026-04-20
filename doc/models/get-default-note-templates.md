
# Get Default Note Templates

*This model accepts additional fields of type array.*

## Structure

`GetDefaultNoteTemplates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetDefaultNoteTemplates[]`](../../doc/models/data-get-default-note-templates.md) | Required | - | getData(): array | setData(array data): void |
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
      "id": 1,
      "name": "Notes",
      "is_global": 1,
      "is_editable": 1,
      "campaigns": [],
      "content": "Heres a note",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 6,
      "name": "Call Disp.",
      "is_global": 1,
      "is_editable": 0,
      "campaigns": [],
      "content": "add product request",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/default?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/default?page=1",
  "next_page_url": "next_page_url8",
  "path": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/default",
  "per_page": 100,
  "prev_page_url": "prev_page_url8",
  "to": 2,
  "total": 2,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

