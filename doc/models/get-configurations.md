
# Get Configurations

*This model accepts additional fields of type array.*

## Structure

`GetConfigurations`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetConfigurations[]`](../../doc/models/data-get-configurations.md) | Required | - | getData(): array | setData(array data): void |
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
  "status": "status6",
  "current_page": 58,
  "data": [
    {
      "id": 2,
      "name": "Configuration 23",
      "default_quantity": 4,
      "price": "19.9900",
      "is_upsell": 1,
      "step_number": 64,
      "created_by": 2,
      "updated_by": "updated_by4",
      "created_at": {
        "date": "2019-05-10 07:12:04.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updated_at": {
        "date": "2019-05-10 07:12:04.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "billing_model": {
        "id": 4,
        "name": "Every 15 Days",
        "expire_cycles": 0,
        "bill_by_type_id": 1,
        "bill_by_days": 15,
        "interval_day": 1,
        "interval_week": 1,
        "type_id": 0,
        "updated_by": 0,
        "created_by": 1,
        "buffer_days": 0,
        "created_at": {
          "date": "2018-04-16 07:21:03.000000",
          "timezone_type": 3,
          "timezone": "America/New_York",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updated_at": "updated_at4",
        "is_archived": 0,
        "is_preserve_quantity": 0,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "product": {
        "id": 1,
        "name": "Flex Seal - Can",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "trial_product": {
        "id": 138,
        "name": "name6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Senior Developer",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updator": "updator6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "first_page_url0",
  "from": 100,
  "last_page": 72,
  "last_page_url": "last_page_url4",
  "next_page_url": "next_page_url6",
  "path": "path6",
  "per_page": 220,
  "prev_page_url": "prev_page_url0",
  "to": 20,
  "total": 32,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

