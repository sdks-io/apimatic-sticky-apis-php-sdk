
# Get Contacts

*This model accepts additional fields of type array.*

## Structure

`GetContacts`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetContacts[]`](../../doc/models/data-get-contacts.md) | Required | - | getData(): array | setData(array data): void |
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
  "status": "status0",
  "current_page": 110,
  "data": [
    {
      "id": 138,
      "email": "email6",
      "origin_id": 168,
      "is_member": 198,
      "created_at": "created_at8",
      "first_name": "first_name0",
      "last_name": "last_name8",
      "phone": "phone0",
      "phone_key": "phone_key2",
      "opted_communications": 18,
      "custom_fields": [
        {
          "id": 88,
          "field_type_id": 36,
          "name": "name8",
          "token_key": "token_key4",
          "is_multi": 60,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "addresses": [
        {
          "id": 32,
          "uuid": "uuid4",
          "first_name": "first_name8",
          "last_name": "last_name6",
          "email": "email8",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": 32,
          "uuid": "uuid4",
          "first_name": "first_name8",
          "last_name": "last_name6",
          "email": "email8",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": 32,
          "uuid": "uuid4",
          "first_name": "first_name8",
          "last_name": "last_name6",
          "email": "email8",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "notes": [
        {
          "id": 230,
          "value": "value2",
          "created_at": "created_at2",
          "updated_at": "updated_at4",
          "deleted_at": "deleted_at8",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": 230,
          "value": "value2",
          "created_at": "created_at2",
          "updated_at": "updated_at4",
          "deleted_at": "deleted_at8",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": 230,
          "value": "value2",
          "created_at": "created_at2",
          "updated_at": "updated_at4",
          "deleted_at": "deleted_at8",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "first_page_url6",
  "from": 48,
  "last_page": 124,
  "last_page_url": "last_page_url2",
  "next_page_url": "next_page_url0",
  "path": "path2",
  "per_page": 168,
  "prev_page_url": "prev_page_url6",
  "to": 32,
  "total": 20,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

