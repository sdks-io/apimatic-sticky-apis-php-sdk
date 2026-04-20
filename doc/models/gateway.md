
# Gateway

*This model accepts additional fields of type array.*

## Structure

`Gateway`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `int` | Required | - | getAccountId(): int | setAccountId(int accountId): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `alias` | `string` | Required | - | getAlias(): string | setAlias(string alias): void |
| `accountName` | `string` | Required | - | getAccountName(): string | setAccountName(string accountName): void |
| `currency` | [`Currency`](../../doc/models/currency.md) | Required | - | getCurrency(): Currency | setCurrency(Currency currency): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "account_id": 10,
  "id": 1,
  "alias": "Dry Run Testing",
  "account_name": "Dry Run Testing",
  "currency": {
    "title": "US Dollar",
    "code": "USD",
    "symbol_left": "$",
    "symbol_right": "",
    "decimal_point": ".",
    "thousands_point": ",",
    "decimal_places": 2,
    "html_entity_name": "$",
    "id": 1,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

