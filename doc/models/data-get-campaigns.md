
# Data Get Campaigns

*This model accepts additional fields of type array.*

## Structure

`DataGetCampaigns`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isActive` | `int` | Required | - | getIsActive(): int | setIsActive(int isActive): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `isArchived` | `int` | Required | - | getIsArchived(): int | setIsArchived(int isArchived): void |
| `isPrepaidBlocked` | `int` | Required | - | getIsPrepaidBlocked(): int | setIsPrepaidBlocked(int isPrepaidBlocked): void |
| `isCustomPriceAllowed` | `int` | Required | - | getIsCustomPriceAllowed(): int | setIsCustomPriceAllowed(int isCustomPriceAllowed): void |
| `isAvsEnabled` | `int` | Required | - | getIsAvsEnabled(): int | setIsAvsEnabled(int isAvsEnabled): void |
| `isCollectionsEnabled` | `int` | Required | - | getIsCollectionsEnabled(): int | setIsCollectionsEnabled(int isCollectionsEnabled): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [UpdatedAt](../../doc/models/updated-at.md)\|null\|string | Required | This is a container for one-of cases. | getUpdatedAt(): | setUpdatedAt( updatedAt): void |
| `archivedAt` | `?string` | Required | - | getArchivedAt(): ?string | setArchivedAt(?string archivedAt): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `preAuthAmount` | `string` | Required | - | getPreAuthAmount(): string | setPreAuthAmount(string preAuthAmount): void |
| `offers` | [`OfferData1[]`](../../doc/models/offer-data-1.md) | Required | - | getOffers(): array | setOffers(array offers): void |
| `channel` | [`Channel`](../../doc/models/channel.md) | Required | - | getChannel(): Channel | setChannel(Channel channel): void |
| `paymentMethods` | [`PaymentMethod[]`](../../doc/models/payment-method.md) | Required | - | getPaymentMethods(): array | setPaymentMethods(array paymentMethods): void |
| `gateway` | [`Gateway`](../../doc/models/gateway.md) | Required | - | getGateway(): Gateway | setGateway(Gateway gateway): void |
| `alternativePayments` | `string[]` | Required | - | getAlternativePayments(): array | setAlternativePayments(array alternativePayments): void |
| `shippingProfiles` | [`ShippingProfile[]`](../../doc/models/shipping-profile.md) | Required | - | getShippingProfiles(): array | setShippingProfiles(array shippingProfiles): void |
| `returnProfiles` | `string[]` | Required | - | getReturnProfiles(): array | setReturnProfiles(array returnProfiles): void |
| `postbackProfiles` | array<[PostbackProfileOneOf0](../../doc/models/postback-profile-one-of-0.md)\|[PostbackProfileOneOf1](../../doc/models/postback-profile-one-of-1.md)> | Required | This is Array of a container for one-of cases. | getPostbackProfiles(): array | setPostbackProfiles(array postbackProfiles): void |
| `couponProfiles` | array<[CouponProfileOneOf0](../../doc/models/coupon-profile-one-of-0.md)\|string> | Required | This is Array of a container for one-of cases. | getCouponProfiles(): array | setCouponProfiles(array couponProfiles): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_active": 246,
  "id": 226,
  "is_archived": 36,
  "is_prepaid_blocked": 128,
  "is_custom_price_allowed": 206,
  "is_avs_enabled": 56,
  "is_collections_enabled": 210,
  "created_at": {
    "date": "2019-04-29 14:31:18.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2019-05-15 08:44:11.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "archived_at": "archived_at6",
  "name": "name6",
  "description": "description6",
  "pre_auth_amount": "pre_auth_amount0",
  "offers": [
    {
      "id": 12,
      "name": "name4",
      "cycle_type_id": 38,
      "expire_cycles": 208,
      "is_seasonal": 244,
      "created_at": {
        "date": "2019-04-29 14:31:18.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updated_at": {
        "date": "2019-05-14 14:43:10.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "is_archived": 78,
      "products": [
        {
          "is_trial_allowed": 252,
          "id": 110,
          "name": "name2",
          "is_bundle": 186,
          "is_custom_bundle": 250,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "is_trial_allowed": 252,
          "id": 110,
          "name": "name2",
          "is_bundle": 186,
          "is_custom_bundle": 250,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "billing_models": [
        {
          "id": 2,
          "name": "Straight Sale",
          "expire_cycles": 1,
          "buffer_days": 0,
          "created_at": {
            "date": "2019-04-29 14:31:18.000000",
            "timezone_type": 3,
            "timezone": "America/New_York",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "updated_at": {
            "date": "date8",
            "timezone_type": 26,
            "timezone": "timezone4",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "type": {
            "id": 0,
            "name": "Straight Sale",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "creator": {
            "department_id": 0,
            "id": 999998,
            "is_active": 1,
            "name": "Lime Light CRM API",
            "email": "admin@limelightcrm.com",
            "call_center_provider_id": 0,
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "updator": {
            "department_id": 84,
            "id": 70,
            "is_active": 90,
            "name": "name6",
            "email": "email0",
            "exampleAdditionalProperty": {
              "key1": "val1",
              "key2": "val2"
            }
          },
          "discount": {
            "percent": 166,
            "amount": "amount2",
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
      ],
      "is_prepaid": 112,
      "type": {
        "id": 1,
        "name": "Bill by cycle",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "cycle_type": {
        "id": 1,
        "name": "Self Recurring",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "terminating_cycle_type": {
        "id": 2,
        "name": "Self recur",
        "description": "On the last cycle continue to recur to the most recent product on the subscription",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "prepaid_profile": {
        "is_subscription": 1,
        "is_cancel_immediate": 0,
        "is_refund_allowed": 1,
        "is_initial_shipping_on_restart": 0,
        "created_at": "2019-04-29 15:17:45",
        "updated_at": null,
        "terms": [
          {
            "cycles": 12,
            "discount_value": "10.00",
            "discount_type": {
              "id": 1,
              "name": "Percent"
            }
          }
        ],
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "trial": {
        "is_custom_duration": 1,
        "days": 30,
        "is_custom_price": 0,
        "price": "price4",
        "is_delayed_billing": 0,
        "delayed_billing": [],
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "cycle_products": [
        {
          "cycle_depth": 0,
          "product_id": 1,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "seasonal_products": [
        {
          "product_id": 12,
          "position": 1,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "is_trial": 218,
      "pivot": {
        "campaign_id": 36,
        "offer_id": 1,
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
  ],
  "channel": {
    "id": 1,
    "name": "Affiliate",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "payment_methods": [
    {
      "label": "AmazonPay",
      "value": "amazonpay",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "gateway": {
    "account_id": 10,
    "id": 1,
    "alias": "Dry Run Testing",
    "account_name": "Dry Run Testing",
    "currency": {
      "title": "US Dollar",
      "code": "USD",
      "symbol_left": "$",
      "symbol_right": "",
      "decimal_point": ".",
      "thousands_point": ",",
      "decimal_places": 2,
      "html_entity_name": "$",
      "id": 1,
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
  "alternative_payments": [
    "alternative_payments8",
    "alternative_payments9",
    "alternative_payments0"
  ],
  "shipping_profiles": [
    {
      "id": 2,
      "name": "Free Shipping",
      "amount_trial": "0.00",
      "amount_recurring": "0.00",
      "type": {
        "id": 1,
        "name": "Basic Mail",
        "code": "BASIC",
        "created_at": {
          "date": "2019-04-29 14:31:21.000000",
          "timezone_type": 3,
          "timezone": "America/New_York",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updated_at": {
          "date": "2019-05-15 08:24:50.000000",
          "timezone_type": 3,
          "timezone": "America/New_York"
        },
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "created_at": {
        "date": "2019-04-29 15:09:28.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updated_at": {
        "date": "2019-05-15 08:24:59.000000",
        "timezone_type": 3,
        "timezone": "America/New_York"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "return_profiles": [
    "return_profiles6",
    "return_profiles7",
    "return_profiles8"
  ],
  "postback_profiles": [
    {
      "id": 246,
      "name": "name4",
      "type_id": 174,
      "url": "url8",
      "is_active": 10,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 246,
      "name": "name4",
      "type_id": 174,
      "url": "url8",
      "is_active": 10,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 246,
      "name": "name4",
      "type_id": 174,
      "url": "url8",
      "is_active": 10,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "coupon_profiles": [
    {
      "id": 6,
      "name": "name0",
      "description": "description0",
      "use_count": 84,
      "discount_amt": "discount_amt0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 6,
      "name": "name0",
      "description": "description0",
      "use_count": 84,
      "discount_amt": "discount_amt0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

