
# Get Terminating Cycle Types

*This model accepts additional fields of type array.*

## Structure

`GetTerminatingCycleTypes`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetTerminatingCycleTypes[]`](../../doc/models/data-get-terminating-cycle-types.md) | Required | - | getData(): array | setData(array data): void |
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
      "name": "Hold",
      "description": "On the last cycle place the subscription on hold",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 2,
      "name": "Self recur",
      "description": "On the last cycle continue to recur to the most recent product on the subscription",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 3,
      "name": "Recur to product",
      "description": "On the last cycle recur to a configured product and place the subscription on hold",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 4,
      "name": "Restart",
      "description": "On the last cycle restart the subscription chain",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 5,
      "name": "Complete",
      "description": "On the last cycle the subscription is complete",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998151/api/offers/terminating_cycle_types?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998151/api/offers/terminating_cycle_types?page=1",
  "next_page_url": "next_page_url4",
  "path": "http://wade.dev2.limelightcrm.com/168998151/api/offers/terminating_cycle_types",
  "per_page": 15,
  "prev_page_url": "prev_page_url2",
  "to": 5,
  "total": 5,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

