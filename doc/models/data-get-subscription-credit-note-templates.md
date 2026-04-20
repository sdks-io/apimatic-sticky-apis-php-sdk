
# Data Get Subscription Credit Note Templates

*This model accepts additional fields of type array.*

## Structure

`DataGetSubscriptionCreditNoteTemplates`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `isGlobal` | `int` | Required | - | getIsGlobal(): int | setIsGlobal(int isGlobal): void |
| `isEditable` | `int` | Required | - | getIsEditable(): int | setIsEditable(int isEditable): void |
| `campaigns` | `string[]` | Required | - | getCampaigns(): array | setCampaigns(array campaigns): void |
| `content` | `string` | Required | - | getContent(): string | setContent(string content): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 3,
  "name": "Defective",
  "is_global": 1,
  "is_editable": 1,
  "campaigns": [],
  "content": "Defective product",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

