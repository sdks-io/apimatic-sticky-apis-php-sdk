
# Data Get Subscription 1

*This model accepts additional fields of type array.*

## Structure

`DataGetSubscription1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `contactId` | `int` | Required | - | getContactId(): int | setContactId(int contactId): void |
| `offerTypeId` | `int` | Required | - | getOfferTypeId(): int | setOfferTypeId(int offerTypeId): void |
| `createdAt` | `string` | Required | - | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `updatedAt` | `string` | Required | - | getUpdatedAt(): string | setUpdatedAt(string updatedAt): void |
| `deletedAt` | `?string` | Required | - | getDeletedAt(): ?string | setDeletedAt(?string deletedAt): void |
| `offerId` | `int` | Required | - | getOfferId(): int | setOfferId(int offerId): void |
| `billingModelId` | `int` | Required | - | getBillingModelId(): int | setBillingModelId(int billingModelId): void |
| `isCompleted` | `bool` | Required | - | getIsCompleted(): bool | setIsCompleted(bool isCompleted): void |
| `isActive` | `bool` | Required | - | getIsActive(): bool | setIsActive(bool isActive): void |
| `isChild` | `bool` | Required | - | getIsChild(): bool | setIsChild(bool isChild): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 149,
  "contact_id": 168,
  "offer_type_id": 5,
  "created_at": "2022-11-22T17:19:31.000000Z",
  "updated_at": "2023-02-14T11:53:47.000000Z",
  "deleted_at": "deleted_at6",
  "offer_id": 16,
  "billing_model_id": 3,
  "is_completed": true,
  "is_active": false,
  "is_child": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

