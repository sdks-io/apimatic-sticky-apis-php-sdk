
# Update Offer Request Update Offer

*This model accepts additional fields of type array.*

## Structure

`UpdateOfferRequestUpdateOffer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `prepaid` | [`Prepaid`](../../doc/models/prepaid.md) | Required | - | getPrepaid(): Prepaid | setPrepaid(Prepaid prepaid): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Updated Prepaid 168998151",
  "prepaid": {
    "is_subscription": 0,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

