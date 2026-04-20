
# Data Get Campaign

*This model accepts additional fields of type array.*

## Structure

`DataGetCampaign`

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
| `updatedAt` | [`UpdatedAtData`](../../doc/models/updated-at-data.md) | Required | - | getUpdatedAt(): UpdatedAtData | setUpdatedAt(UpdatedAtData updatedAt): void |
| `archivedAt` | `?string` | Required | - | getArchivedAt(): ?string | setArchivedAt(?string archivedAt): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `preAuthAmount` | `string` | Required | - | getPreAuthAmount(): string | setPreAuthAmount(string preAuthAmount): void |
| `offers` | [`OfferData[]`](../../doc/models/offer-data.md) | Required | - | getOffers(): array | setOffers(array offers): void |
| `channel` | [`Channel`](../../doc/models/channel.md) | Required | - | getChannel(): Channel | setChannel(Channel channel): void |
| `paymentMethods` | [`PaymentMethod[]`](../../doc/models/payment-method.md) | Required | - | getPaymentMethods(): array | setPaymentMethods(array paymentMethods): void |
| `gateway` | [`Gateway`](../../doc/models/gateway.md) | Required | - | getGateway(): Gateway | setGateway(Gateway gateway): void |
| `alternativePayments` | `string[]` | Required | - | getAlternativePayments(): array | setAlternativePayments(array alternativePayments): void |
| `shippingProfiles` | [`ShippingProfile[]`](../../doc/models/shipping-profile.md) | Required | - | getShippingProfiles(): array | setShippingProfiles(array shippingProfiles): void |
| `returnProfiles` | `string[]` | Required | - | getReturnProfiles(): array | setReturnProfiles(array returnProfiles): void |
| `postbackProfiles` | `string[]` | Required | - | getPostbackProfiles(): array | setPostbackProfiles(array postbackProfiles): void |
| `couponProfiles` | [`CouponProfile[]`](../../doc/models/coupon-profile.md) | Required | - | getCouponProfiles(): array | setCouponProfiles(array couponProfiles): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_active": 70,
  "id": 50,
  "is_archived": 116,
  "is_prepaid_blocked": 48,
  "is_custom_price_allowed": 30,
  "is_avs_enabled": 136,
  "is_collections_enabled": 34,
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
    "date": "2019-05-14 14:30:09.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "archived_at": "archived_at2",
  "name": "name2",
  "description": "description8",
  "pre_auth_amount": "pre_auth_amount6",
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
        "date": "2019-05-14 14:30:09.000000",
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
    "alternative_payments4"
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
    "return_profiles2"
  ],
  "postback_profiles": [
    "postback_profiles5"
  ],
  "coupon_profiles": [
    {
      "id": 1,
      "name": "Five Off",
      "description": "Coupon",
      "use_count": 1,
      "discount_amt": "5.00",
      "discount_pct": "0.00",
      "minimum_purchase": "0.00",
      "is_lifetime": 0,
      "is_active": 1,
      "created_at": {
        "date": "2019-04-29 15:03:05.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updated_at": {
        "date": "2019-05-15 08:30:30.000000",
        "timezone_type": 3,
        "timezone": "America/New_York",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "expires_at": "expires_at0",
      "is_free_shipping": 0,
      "promo_code_count": 2,
      "limits": "limits4",
      "creator": {
        "department_id": 3,
        "id": 2,
        "is_active": 1,
        "name": "Primary Admin",
        "email": "developers@limelightcrm.com",
        "call_center_provider_id": 0,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "updator": {
        "department_id": 0,
        "id": 1,
        "is_active": 1,
        "name": "Lime Light CRM",
        "email": "admin@limelightcrm.com",
        "call_center_provider_id": 0,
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

