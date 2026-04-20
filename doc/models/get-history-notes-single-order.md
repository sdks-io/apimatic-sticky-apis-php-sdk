
# Get History Notes Single Order

*This model accepts additional fields of type array.*

## Structure

`GetHistoryNotesSingleOrder`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetHistoryNotesSingleOrder[]`](../../doc/models/data-get-history-notes-single-order.md) | Required | - | getData(): array | setData(array data): void |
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
      "order_id": 27871,
      "message": "demoapi",
      "created_at": {
        "date": "2018-11-09 09:37:59.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "author": {
        "id": 1000001,
        "is_active": 1,
        "name": "demoapi",
        "email": "demoapi@limelightcrm.com",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "type_name": "Created Order (API)",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "order_id": 27871,
      "message": "Successful gift order. Recipient email: gift@email.com",
      "created_at": {
        "date": "2018-11-09 09:37:59.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "author": {
        "id": 999999,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "type_name": "Added recipient email",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "order_id": 27871,
      "message": "This is a test order using new_order",
      "created_at": {
        "date": "2018-11-09 09:37:59.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "author": {
        "id": 999998,
        "is_active": 1,
        "name": "Lime Light CRM API",
        "email": "admin@limelightcrm.com",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "type_name": "Added Notes",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/27871/histories?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "https://dnvbdemo.sticky.io/api/v2/orders/27871/histories?page=1",
  "next_page_url": "next_page_url0",
  "path": "https://dnvbdemo.sticky.io/api/v2/orders/27871/histories",
  "per_page": 100,
  "prev_page_url": "prev_page_url6",
  "to": 3,
  "total": 3,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

