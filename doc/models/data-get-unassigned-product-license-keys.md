
# Data Get Unassigned Product License Keys

*This model accepts additional fields of type array.*

## Structure

`DataGetUnassignedProductLicenseKeys`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `key` | `string` | Required | - | getKey(): string | setKey(string key): void |
| `productId` | `int` | Required | - | getProductId(): int | setProductId(int productId): void |
| `statusId` | `int` | Required | - | getStatusId(): int | setStatusId(int statusId): void |
| `orderId` | `?string` | Required | - | getOrderId(): ?string | setOrderId(?string orderId): void |
| `heldAt` | `?string` | Required | - | getHeldAt(): ?string | setHeldAt(?string heldAt): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `statusName` | `string` | Required | - | getStatusName(): string | setStatusName(string statusName): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 2,
  "key": "1234asdf",
  "product_id": 78,
  "status_id": 0,
  "order_id": "order_id8",
  "held_at": "held_at0",
  "created_at": "2019-02-04 12:36:51",
  "status_name": "New",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

