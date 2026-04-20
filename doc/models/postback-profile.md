
# Postback Profile

*This model accepts additional fields of type array.*

## Structure

`PostbackProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `url` | `string` | Required | - | getUrl(): string | setUrl(string url): void |
| `isActive` | `int` | Required | - | getIsActive(): int | setIsActive(int isActive): void |
| `isGlobal` | `int` | Required | - | getIsGlobal(): int | setIsGlobal(int isGlobal): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `httpMethod` | `string` | Required | - | getHttpMethod(): string | setHttpMethod(string httpMethod): void |
| `type` | `string` | Required | - | getType(): string | setType(string type): void |
| `headers` | [`Header[]`](../../doc/models/header.md) | Required | - | getHeaders(): array | setHeaders(array headers): void |
| `campaigns` | array<string\|int> | Required | This is Array of a container for one-of cases. | getCampaigns(): array | setCampaigns(array campaigns): void |
| `triggers` | array<string,int>\|string[] | Required | This is a container for one-of cases. | getTriggers(): array | setTriggers(array triggers): void |
| `triggerTypeId` | int\|null\|string\|null | Required | This is a container for one-of cases. | getTriggerTypeId(): | setTriggerTypeId( triggerTypeId): void |
| `creator` | [`Creator`](../../doc/models/creator.md) | Required | - | getCreator(): Creator | setCreator(Creator creator): void |
| `updator` | `?string` | Required | - | getUpdator(): ?string | setUpdator(?string updator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 58,
  "name": "name0",
  "type_id": 242,
  "url": "url4",
  "is_active": 78,
  "is_global": 40,
  "created_at": "created_at8",
  "updated_at": "updated_at6",
  "http_method": "http_method0",
  "type": "type0",
  "headers": [
    {
      "id": 1,
      "postback_id": 1,
      "key": "Header",
      "value": "Value",
      "created_by": 2,
      "updated_by": 0,
      "created_at": "2019-04-29 15:35:38",
      "updated_at": "2019-04-29 15:35:38",
      "deleted_at": "deleted_at0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "campaigns": [
    "String2",
    "String3"
  ],
  "triggers": {
    "key0": 206
  },
  "trigger_type_id": 196,
  "creator": {
    "department_id": 0,
    "id": 999998,
    "is_active": 1,
    "name": "Lime Light CRM API",
    "email": "admin@limelightcrm.com",
    "call_center_provider_id": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updator": "updator6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

