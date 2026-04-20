
# Data Get Assigned License Keys

*This model accepts additional fields of type array.*

## Structure

`DataGetAssignedLicenseKeys`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `productName` | `string` | Required | - | getProductName(): string | setProductName(string productName): void |
| `key` | `string` | Required | - | getKey(): string | setKey(string key): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "product_id": 456,
  "product_name": "plk product",
  "key": "licensekey50",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

