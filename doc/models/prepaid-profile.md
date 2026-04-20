
# Prepaid Profile

*This model accepts additional fields of type array.*

## Structure

`PrepaidProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isSubscription` | `?int` | Optional | - | getIsSubscription(): ?int | setIsSubscription(?int isSubscription): void |
| `isCancelImmediate` | `?int` | Optional | - | getIsCancelImmediate(): ?int | setIsCancelImmediate(?int isCancelImmediate): void |
| `isRefundAllowed` | `?int` | Optional | - | getIsRefundAllowed(): ?int | setIsRefundAllowed(?int isRefundAllowed): void |
| `isInitialShippingOnRestart` | `?int` | Optional | - | getIsInitialShippingOnRestart(): ?int | setIsInitialShippingOnRestart(?int isInitialShippingOnRestart): void |
| `createdAt` | `?string` | Optional | - | getCreatedAt(): ?string | setCreatedAt(?string createdAt): void |
| `updatedAt` | `?string` | Optional | - | getUpdatedAt(): ?string | setUpdatedAt(?string updatedAt): void |
| `terms` | [`?(Term[])`](../../doc/models/term.md) | Optional | - | getTerms(): ?array | setTerms(?array terms): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_subscription": 62,
  "is_cancel_immediate": 186,
  "is_refund_allowed": 240,
  "is_initial_shipping_on_restart": 136,
  "created_at": "created_at0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

