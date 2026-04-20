
# Postback Profile One of 0

*This model accepts additional fields of type array.*

## Structure

`PostbackProfileOneOf0`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `?int` | Optional | - | getId(): ?int | setId(?int id): void |
| `name` | `?string` | Optional | - | getName(): ?string | setName(?string name): void |
| `typeId` | `?int` | Optional | - | getTypeId(): ?int | setTypeId(?int typeId): void |
| `url` | `?string` | Optional | - | getUrl(): ?string | setUrl(?string url): void |
| `isActive` | `?int` | Optional | - | getIsActive(): ?int | setIsActive(?int isActive): void |
| `isGlobal` | `?int` | Optional | - | getIsGlobal(): ?int | setIsGlobal(?int isGlobal): void |
| `createdAt` | `?string` | Optional | - | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `updatedAt` | `?string` | Optional | - | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `httpMethod` | `?string` | Optional | - | getHttpMethod(): ?string | setHttpMethod(?string httpMethod): void |
| `type` | `?string` | Optional | - | getType(): ?string | setType(?string type): void |
| `headers` | [`?(Header[])`](../../doc/models/header.md) | Optional | - | getHeaders(): ?array | setHeaders(?array headers): void |
| `campaigns` | `?(int[])` | Optional | - | getCampaigns(): ?array | setCampaigns(?array campaigns): void |
| `triggers` | array<string,int>\|string[]\|null | Optional | This is a container for one-of cases. | getTriggers(): ?array | setTriggers(?array triggers): void |
| `triggerTypeId` | int\|null\|string\|null | Optional | This is a container for one-of cases. | getTriggerTypeId(): | setTriggerTypeId( triggerTypeId): void |
| `creator` | [`?Creator`](../../doc/models/creator.md) | Optional | - | getCreator(): ?Creator | setCreator(?Creator creator): void |
| `updator` | `?string` | Optional | - | getUpdator(): ?string | setUpdator(?string updator): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 246,
  "name": "name4",
  "type_id": 174,
  "url": "url8",
  "is_active": 10,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

