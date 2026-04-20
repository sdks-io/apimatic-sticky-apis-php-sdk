
# Currency

*This model accepts additional fields of type array.*

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `title` | `string` | Required | - | getTitle(): string | setTitle(string title): void |
| `code` | `string` | Required | - | getCode(): string | setCode(string code): void |
| `symbolLeft` | `string` | Required | - | getSymbolLeft(): string | setSymbolLeft(string symbolLeft): void |
| `symbolRight` | `string` | Required | - | getSymbolRight(): string | setSymbolRight(string symbolRight): void |
| `decimalPoint` | `string` | Required | - | getDecimalPoint(): string | setDecimalPoint(string decimalPoint): void |
| `thousandsPoint` | `string` | Required | - | getThousandsPoint(): string | setThousandsPoint(string thousandsPoint): void |
| `decimalPlaces` | `int` | Required | - | getDecimalPlaces(): int | setDecimalPlaces(int decimalPlaces): void |
| `htmlEntityName` | `string` | Required | - | getHtmlEntityName(): string | setHtmlEntityName(string htmlEntityName): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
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
}
```

