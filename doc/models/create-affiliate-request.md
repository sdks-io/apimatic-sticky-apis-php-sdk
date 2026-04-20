
# Create Affiliate Request

*This model accepts additional fields of type array.*

## Structure

`CreateAffiliateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `typeId` | `int` | Required | - | getTypeId(): int | setTypeId(int typeId): void |
| `value` | `string` | Required | - | getValue(): string | setValue(string value): void |
| `network` | `string` | Required | - | getNetwork(): string | setNetwork(string network): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type_id": 3,
  "value": "Red Crane Marketing LLC",
  "network": "www.redcranemarketing.example.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

