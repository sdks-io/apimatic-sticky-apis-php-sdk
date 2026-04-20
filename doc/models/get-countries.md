
# Get Countries

*This model accepts additional fields of type array.*

## Structure

`GetCountries`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetCountries[]`](../../doc/models/data-get-countries.md) | Required | - | getData(): array | setData(array data): void |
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
  "status": "SUCCESS",
  "current_page": 1,
  "data": [
    {
      "iso_numeric": 4,
      "calling_code": "93",
      "id": 1,
      "name": "Afghanistan",
      "iso_2": "AF",
      "iso_3": "AFG",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 8,
      "calling_code": "355",
      "id": 2,
      "name": "Albania",
      "iso_2": "AL",
      "iso_3": "ALB",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 12,
      "calling_code": "213",
      "id": 3,
      "name": "Algeria",
      "iso_2": "DZ",
      "iso_3": "DZA",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 16,
      "calling_code": "1",
      "id": 4,
      "name": "American Samoa",
      "iso_2": "AS",
      "iso_3": "ASM",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 20,
      "calling_code": "376",
      "id": 5,
      "name": "Andorra",
      "iso_2": "AD",
      "iso_3": "AND",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 24,
      "calling_code": "244",
      "id": 6,
      "name": "Angola",
      "iso_2": "AO",
      "iso_3": "AGO",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 660,
      "calling_code": "1",
      "id": 7,
      "name": "Anguilla",
      "iso_2": "AI",
      "iso_3": "AIA",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 10,
      "calling_code": "",
      "id": 8,
      "name": "Antarctica",
      "iso_2": "AQ",
      "iso_3": "ATA",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 28,
      "calling_code": "1",
      "id": 9,
      "name": "Antigua and Barbuda",
      "iso_2": "AG",
      "iso_3": "ATG",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 32,
      "calling_code": "54",
      "id": 10,
      "name": "Argentina",
      "iso_2": "AR",
      "iso_3": "ARG",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 51,
      "calling_code": "374",
      "id": 11,
      "name": "Armenia",
      "iso_2": "AM",
      "iso_3": "ARM",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 533,
      "calling_code": "297",
      "id": 12,
      "name": "Aruba",
      "iso_2": "AW",
      "iso_3": "ABW",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 36,
      "calling_code": "61",
      "id": 13,
      "name": "Australia",
      "iso_2": "AU",
      "iso_3": "AUS",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 40,
      "calling_code": "43",
      "id": 14,
      "name": "Austria",
      "iso_2": "AT",
      "iso_3": "AUT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "iso_numeric": 31,
      "calling_code": "994",
      "id": 15,
      "name": "Azerbaijan",
      "iso_2": "AZ",
      "iso_3": "AZE",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "http://wade.dev.limelightcrm.com/167298207/api/contacts/countries?page=1",
  "from": 1,
  "last_page": 18,
  "last_page_url": "http://wade.dev.limelightcrm.com/167298207/api/contacts/countries?page=18",
  "next_page_url": "http://wade.dev.limelightcrm.com/167298207/api/contacts/countries?page=2",
  "path": "http://wade.dev.limelightcrm.com/167298207/api/contacts/countries",
  "per_page": 15,
  "prev_page_url": "prev_page_url2",
  "to": 15,
  "total": 257,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

