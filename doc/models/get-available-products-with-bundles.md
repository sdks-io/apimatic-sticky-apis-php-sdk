
# Get Available Products with Bundles

*This model accepts additional fields of type array.*

## Structure

`GetAvailableProductsWithBundles`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetAvailableProductsWithBundles[]`](../../doc/models/data-get-available-products-with-bundles.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "status0",
  "data": [
    {
      "id": 1,
      "name": "Movie Ticket",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "children": [],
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
```

