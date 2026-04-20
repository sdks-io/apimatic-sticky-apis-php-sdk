
# Data Get Children Subscriptions

*This model accepts additional fields of type array.*

## Structure

`DataGetChildrenSubscriptions`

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
| `laravelThroughKey` | `int` | Required | - | getLaravelThroughKey(): int | setLaravelThroughKey(int laravelThroughKey): void |
| `isChild` | `bool` | Required | - | getIsChild(): bool | setIsChild(bool isChild): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id": 237,
  "contact_id": 181,
  "offer_type_id": 5,
  "created_at": "2023-03-20T16:38:28.000000Z",
  "updated_at": "2023-03-20T16:40:53.000000Z",
  "deleted_at": "deleted_at0",
  "offer_id": 16,
  "billing_model_id": 4,
  "is_completed": false,
  "is_active": false,
  "laravel_through_key": 17749,
  "is_child": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

