
# Create Offer Request

*This model accepts additional fields of type array.*

## Structure

`CreateOfferRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `billingModels` | [`BillingModelCreateOfferRequest[]`](../../doc/models/billing-model-create-offer-request.md) | Required | - | getBillingModels(): array | setBillingModels(array billingModels): void |
| `products` | [`ProductCreateOfferRequest[]`](../../doc/models/product-create-offer-request.md) | Required | - | getProducts(): array | setProducts(array products): void |
| `recurring` | [`Recurring`](../../doc/models/recurring.md) | Required | - | getRecurring(): Recurring | setRecurring(Recurring recurring): void |
| `isTrial` | `int` | Required | - | getIsTrial(): int | setIsTrial(int isTrial): void |
| `trial` | [`TrialCreateOfferRequest`](../../doc/models/trial-create-offer-request.md) | Required | - | getTrial(): TrialCreateOfferRequest | setTrial(TrialCreateOfferRequest trial): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "Standard Offer",
  "billing_models": [
    {
      "id": 2,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 3,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 5,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 6,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 7,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 8,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 9,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "products": [
    {
      "id": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 2,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 3,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 4,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 5,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 6,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 7,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 8,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 9,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 10,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "recurring": {
    "terminating_cycle_type_id": 5,
    "cycle_type_id": 1,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "is_trial": 1,
  "trial": {
    "is_custom_duration": 1,
    "days": 5,
    "is_custom_price": 1,
    "price": 0,
    "is_delayed_billing": 1,
    "delayed_billing": {
      "days": 2,
      "is_custom_price": 1,
      "price": 99.99,
      "default_days": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

