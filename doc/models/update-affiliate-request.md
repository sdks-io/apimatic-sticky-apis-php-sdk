
# Update Affiliate Request

*This model accepts additional fields of type array.*

## Structure

`UpdateAffiliateRequest`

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
  "type_id": 1,
  "value": "VortexAffiliated NYC",
  "network": "www.affiliaty-updated.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

