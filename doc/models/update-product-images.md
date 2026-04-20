
# Update Product Images

*This model accepts additional fields of type array.*

## Structure

`UpdateProductImages`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataUpdateProductImages[]`](../../doc/models/data-update-product-images.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": [
    {
      "id": 5,
      "uuid": "73c17b54-72dc-493d-b3e0-5655cea1c1ce",
      "alias": "google-logo5",
      "created_at": "2021-09-13T14:26:34.000000Z",
      "updated_at": "2021-09-13T14:26:34.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-5/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 4,
      "uuid": "470d196e-b9ff-46e0-bb85-c707621c66d0",
      "alias": "google-logo4",
      "created_at": "2021-09-13T14:26:27.000000Z",
      "updated_at": "2021-09-13T14:26:27.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-4/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0,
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

