
# Get Prospect Interests

*This model accepts additional fields of type array.*

## Structure

`GetProspectInterests`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetProspectInterests[]`](../../doc/models/data-get-prospect-interests.md) | Required | - | getData(): array | setData(array data): void |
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
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10241,
      "type_id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10467,
      "type_id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10470,
      "type_id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10478,
      "type_id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10734,
      "type_id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 10760,
      "type_id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 11084,
      "type_id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "contact_id": 7,
      "entity_type_id": 2,
      "entity_id": 11152,
      "type_id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "contact_id": 7,
      "entity_type_id": 5,
      "entity_id": 1,
      "type_id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "http://denys.dev2.sticky.io/dev/api/v2/prospects/1/interests?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://denys.dev2.sticky.io/dev/api/v2/prospects/1/interests?page=1",
  "next_page_url": "next_page_url4",
  "path": "http://denys.dev2.sticky.io/dev/api/v2/prospects/1/interests",
  "per_page": 15,
  "prev_page_url": "prev_page_url2",
  "to": 9,
  "total": 9,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

