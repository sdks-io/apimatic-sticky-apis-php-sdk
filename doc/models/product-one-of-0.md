
# Product One of 0

*This model accepts additional fields of type array.*

## Structure

`ProductOneOf0`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isTrialAllowed` | `?int` | Optional | - | getIsTrialAllowed(): ?int | setIsTrialAllowed(?int isTrialAllowed): void |
| `id` | `?int` | Optional | - | getId(): ?int | setId(?int id): void |
| `name` | `?string` | Optional | - | getName(): ?string | setName(?string name): void |
| `isBundle` | `?int` | Optional | - | getIsBundle(): ?int | setIsBundle(?int isBundle): void |
| `isCustomBundle` | `?int` | Optional | - | getIsCustomBundle(): ?int | setIsCustomBundle(?int isCustomBundle): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_trial_allowed": 1,
  "id": 1,
  "name": "Movie Ticket",
  "is_bundle": 0,
  "is_custom_bundle": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

