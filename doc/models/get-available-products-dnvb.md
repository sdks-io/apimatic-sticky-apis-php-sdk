
# Get Available Products Dnvb

*This model accepts additional fields of type array.*

## Structure

`GetAvailableProductsDnvb`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataGetAvailableProductsDnvb[]`](../../doc/models/data-get-available-products-dnvb.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": [
    {
      "id": 1,
      "name": "Movie Ticket",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 2,
      "name": "Hat",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 3,
      "name": "E-Magazine",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 4,
      "name": "Shirt",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 5,
      "name": "Limited Edition Slinky",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 6,
      "name": "Beauty Box 1",
      "is_bundle": 1,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 7,
      "name": "Beauty Box 2",
      "is_bundle": 1,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 8,
      "name": "Beauty Box 3",
      "is_bundle": 1,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 9,
      "name": "Beauty Box 4",
      "is_bundle": 1,
      "is_custom_bundle": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 10,
      "name": "Beauty Box 5",
      "is_bundle": 1,
      "is_custom_bundle": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 11,
      "name": "Beauty Box 6",
      "is_bundle": 1,
      "is_custom_bundle": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 12,
      "name": "Lipstick",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 13,
      "name": "Blush",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 14,
      "name": "Mascara",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 15,
      "name": "Applicator Brush",
      "is_bundle": 0,
      "is_custom_bundle": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 16,
      "name": "Eyeshadow",
      "is_bundle": 0,
      "is_custom_bundle": 0,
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

