
# Force Next Gateway by Order I Ds Request

*This model accepts additional fields of type array.*

## Structure

`ForceNextGatewayByOrderIDsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `view` | `string` | Required | - | getView(): string | setView(string view): void |
| `gatewayId` | `int` | Required | - | getGatewayId(): int | setGatewayId(int gatewayId): void |
| `isPreserve` | `int` | Required | - | getIsPreserve(): int | setIsPreserve(int isPreserve): void |
| `keys` | `int[]` | Required | - | getKeys(): array | setKeys(array keys): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "view": "order",
  "gateway_id": 132,
  "is_preserve": 1,
  "keys": [
    29500,
    29501
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

