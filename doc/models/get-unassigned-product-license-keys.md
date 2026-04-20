
# Get Unassigned Product License Keys

*This model accepts additional fields of type array.*

## Structure

`GetUnassignedProductLicenseKeys`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetUnassignedProductLicenseKeys[]`](../../doc/models/data-get-unassigned-product-license-keys.md) | Required | - | getData(): array | setData(array data): void |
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
      "key": "1234asdf",
      "product_id": 78,
      "status_id": 0,
      "order_id": "order_id4",
      "held_at": "held_at6",
      "created_at": "2019-02-04 12:36:51",
      "status_name": "New",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 3,
      "key": "asdaf123213",
      "product_id": 78,
      "status_id": 0,
      "order_id": "order_id4",
      "held_at": "held_at6",
      "created_at": "2019-02-04 12:37:01",
      "status_name": "New",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 4,
      "key": "1235645asdasdasd",
      "product_id": 78,
      "status_id": 0,
      "order_id": "order_id4",
      "held_at": "held_at6",
      "created_at": "2019-02-04 12:37:09",
      "status_name": "New",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "http://ricardo.dev2.limelightcrm.com/cloud/api/v2/products/78/licenses/unassigned?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://ricardo.dev2.limelightcrm.com/cloud/api/v2/products/78/licenses/unassigned?page=1",
  "next_page_url": "next_page_url6",
  "path": "http://ricardo.dev2.limelightcrm.com/cloud/api/v2/products/78/licenses/unassigned",
  "per_page": 15,
  "prev_page_url": "prev_page_url0",
  "to": 3,
  "total": 3,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

