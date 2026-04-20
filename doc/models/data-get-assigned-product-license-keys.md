
# Data Get Assigned Product License Keys

*This model accepts additional fields of type array.*

## Structure

`DataGetAssignedProductLicenseKeys`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `key` | `string` | Required | - | getKey(): string | setKey(string key): void |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `statusId` | `int` | Required | - | getStatusId(): int | setStatusId(int statusId): void |
| `heldAt` | `string` | Required | - | getHeldAt(): string | setHeldAt(string heldAt): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `statusName` | `string` | Required | - | getStatusName(): string | setStatusName(string statusName): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 1,
  "key": "123456klolp",
  "product_id": 78,
  "status_id": 2,
  "held_at": "2019-02-04 12:37:32",
  "created_at": "2019-02-04 12:27:11",
  "status_name": "Assigned",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

