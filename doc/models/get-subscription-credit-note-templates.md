
# Get Subscription Credit Note Templates

*This model accepts additional fields of type array.*

## Structure

`GetSubscriptionCreditNoteTemplates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetSubscriptionCreditNoteTemplates[]`](../../doc/models/data-get-subscription-credit-note-templates.md) | Required | - | getData(): array | setData(array data): void |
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
      "id": 13,
      "name": "fddfd",
      "is_global": 1,
      "is_editable": 0,
      "campaigns": [],
      "content": "fdfdf",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/subscription_credit?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/subscription_credit?page=1",
  "next_page_url": "next_page_url4",
  "path": "http://dnvbdemo.sticky.io/api/v2/orders/histories/notes/templates/subscription_credit",
  "per_page": 100,
  "prev_page_url": "prev_page_url2",
  "to": 1,
  "total": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

