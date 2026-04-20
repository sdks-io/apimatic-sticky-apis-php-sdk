
# Create Prospect Interest

*This model accepts additional fields of type array.*

## Structure

`CreateProspectInterest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataCreateProspectInterest`](../../doc/models/data-create-prospect-interest.md) | Required | - | getData(): DataCreateProspectInterest | setData(DataCreateProspectInterest data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "type_id": 2,
    "contact_id": 7,
    "entity_type_id": 3,
    "entity_id": "4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

