
# Unit Update Trial Workflow Request

*This model accepts additional fields of type array.*

## Structure

`UnitUpdateTrialWorkflowRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `stepNumber` | `int` | Required | - | getStepNumber(): int | setStepNumber(int stepNumber): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `duration` | `int` | Required | - | getDuration(): int | setDuration(int duration): void |
| `price` | `float` | Required | - | getPrice(): float | setPrice(float price): void |
| `isParentCancellable` | `int` | Required | - | getIsParentCancellable(): int | setIsParentCancellable(int isParentCancellable): void |
| `productId` | `?int` | Optional | - | getProductId(): ?int | setProductId(?int productId): void |
| `isShippable` | `int` | Required | - | getIsShippable(): int | setIsShippable(int isShippable): void |
| `isNotifiable` | `int` | Required | - | getIsNotifiable(): int | setIsNotifiable(int isNotifiable): void |
| `isOneTimePairable` | `int` | Required | - | getIsOneTimePairable(): int | setIsOneTimePairable(int isOneTimePairable): void |
| `shippingPriceTypeId` | `?int` | Optional | - | getShippingPriceTypeId(): ?int | setShippingPriceTypeId(?int shippingPriceTypeId): void |
| `shippingPrice` | `?float` | Optional | - | getShippingPrice(): ?float | setShippingPrice(?float shippingPrice): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "step_number": 1,
  "name": "Reservation Charge",
  "duration": 2,
  "price": 2.75,
  "is_parent_cancellable": 0,
  "product_id": 4,
  "is_shippable": 0,
  "is_notifiable": 0,
  "is_one_time_pairable": 0,
  "shipping_price_type_id": 4,
  "shipping_price": 4.95,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

