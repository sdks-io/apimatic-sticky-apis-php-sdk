
# Set Variant Images

*This model accepts additional fields of type array.*

## Structure

`SetVariantImages`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataSetVariantImages[]`](../../doc/models/data-set-variant-images.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": [
    {
      "id": 1,
      "uuid": "0812ebdf-ec1c-4702-921f-69772295247b",
      "alias": "google-logo",
      "created_at": "2021-09-13T14:25:41.000000Z",
      "updated_at": "2021-09-13T14:25:41.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 6,
      "uuid": "a90b37c8-e159-4eda-897e-96837b607a9d",
      "alias": "google-logo6",
      "created_at": "2021-09-13T14:26:45.000000Z",
      "updated_at": "2021-09-13T14:26:45.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-6/vkVajfRz_400x400.jpg",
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

