
# Attach Product Images

*This model accepts additional fields of type array.*

## Structure

`AttachProductImages`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataAttachProductImages[]`](../../doc/models/data-attach-product-images.md) | Required | - | getData(): array | setData(array data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": [
    {
      "id": 3,
      "uuid": "7f794feb-df1d-4b93-94bf-6db3d67abdf0",
      "alias": "google-logo3",
      "created_at": "2021-09-13T14:26:19.000000Z",
      "updated_at": "2021-09-13T14:26:19.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-3/vkVajfRz_400x400.jpg",
      "is_default": 0,
      "is_default_email": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 2,
      "uuid": "d996c850-d124-4b29-87c9-fcfc74c37efe",
      "alias": "google-logo2",
      "created_at": "2021-09-13T14:26:03.000000Z",
      "updated_at": "2021-09-13T14:26:03.000000Z",
      "path": "https://pbs.twimg.com/profile_images/1216813945408966663-2/vkVajfRz_400x400.jpg",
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

