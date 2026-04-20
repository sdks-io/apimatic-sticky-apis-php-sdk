
# Get Users

*This model accepts additional fields of type array.*

## Structure

`GetUsers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetUsers[]`](../../doc/models/data-get-users.md) | Required | - | getData(): array | setData(array data): void |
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
      "department_id": 3,
      "timezone": "America/New_York",
      "id": 2,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "dtroshuk@sticky.io",
      "call_center_provider_id": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 0,
      "timezone": "America/New_York",
      "id": 999998,
      "is_active": 1,
      "name": "sticky.io API",
      "email": "admin@sticky.io",
      "call_center_provider_id": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 0,
      "timezone": "America/New_York",
      "id": 999999,
      "is_active": 1,
      "name": "sticky.io",
      "email": "admin@sticky.io",
      "call_center_provider_id": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000002,
      "is_active": 1,
      "name": "n/a",
      "email": "",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000003,
      "is_active": 1,
      "name": "n/a",
      "email": "",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000004,
      "is_active": 1,
      "name": "BDP Agent",
      "email": "",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000005,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "troshuk@gmail.com",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000006,
      "is_active": 1,
      "name": "n/a",
      "email": "",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000007,
      "is_active": 1,
      "name": "n/a",
      "email": "",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000008,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000009,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "dtroshuk@sticky.io",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000010,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "dtroshuktest@gmail.com",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000013,
      "is_active": 1,
      "name": "n/a",
      "email": "",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000014,
      "is_active": 1,
      "name": "n/a",
      "email": "mmartin1@sticky.io",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000015,
      "is_active": 1,
      "name": "Matt Testing",
      "email": "mmartin@limelightcrm.com",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 19,
      "timezone": "America/New_York",
      "id": 1000016,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "dtroshuk@sticky.io",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 19,
      "timezone": "America/New_York",
      "id": 1000019,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "department_id": 17,
      "timezone": "America/New_York",
      "id": 1000020,
      "is_active": 1,
      "name": "Denys Troshuk",
      "email": "",
      "call_center_provider_id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "http://denys.dev2.sticky.io/dev/api/v2/users?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://denys.dev2.sticky.io/dev/api/v2/users?page=1",
  "next_page_url": "next_page_url6",
  "path": "http://denys.dev2.sticky.io/dev/api/v2/users",
  "per_page": 100,
  "prev_page_url": "prev_page_url2",
  "to": 18,
  "total": 18,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

