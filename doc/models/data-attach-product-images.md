
# Data Attach Product Images

*This model accepts additional fields of type array.*

## Structure

`DataAttachProductImages`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `uuid` | `string` | Required | - | getUuid(): string | setUuid(string uuid): void |
| `alias` | `string` | Required | - | getAlias(): string | setAlias(string alias): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `path` | `string` | Required | - | getPath(): string | setPath(string path): void |
| `isDefault` | `int` | Required | - | getIsDefault(): int | setIsDefault(int isDefault): void |
| `isDefaultEmail` | `int` | Required | - | getIsDefaultEmail(): int | setIsDefaultEmail(int isDefaultEmail): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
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
}
```

