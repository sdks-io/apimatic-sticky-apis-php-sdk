
# Data Add Campaign

*This model accepts additional fields of type array.*

## Structure

`DataAddCampaign`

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
| `offers` | [`Offer[]`](../../doc/models/offer.md) | Required | - | getOffers(): array | setOffers(array offers): void |
| `channel` | [`Channel`](../../doc/models/channel.md) | Required | - | getChannel(): Channel | setChannel(Channel channel): void |
| `paymentMethods` | [`PaymentMethod[]`](../../doc/models/payment-method.md) | Required | - | getPaymentMethods(): array | setPaymentMethods(array paymentMethods): void |
| `gateway` | [`Gateway`](../../doc/models/gateway.md) | Required | - | getGateway(): Gateway | setGateway(Gateway gateway): void |
| `alternativePayments` | `string[]` | Required | - | getAlternativePayments(): array | setAlternativePayments(array alternativePayments): void |
| `shippingProfiles` | [`ShippingProfile[]`](../../doc/models/shipping-profile.md) | Required | - | getShippingProfiles(): array | setShippingProfiles(array shippingProfiles): void |
| `returnProfiles` | `string[]` | Required | - | getReturnProfiles(): array | setReturnProfiles(array returnProfiles): void |
| `postbackProfiles` | [`PostbackProfile[]`](../../doc/models/postback-profile.md) | Required | - | getPostbackProfiles(): array | setPostbackProfiles(array postbackProfiles): void |
| `couponProfiles` | [`CouponProfile[]`](../../doc/models/coupon-profile.md) | Required | - | getCouponProfiles(): array | setCouponProfiles(array couponProfiles): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_active": 56,
  "id": 36,
  "is_archived": 102,
  "is_prepaid_blocked": 194,
  "is_custom_price_allowed": 16,
  "is_avs_enabled": 122,
  "is_collections_enabled": 20,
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
  "archived_at": "archived_at4",
  "name": "name4",
  "description": "description4",
  "pre_auth_amount": "pre_auth_amount8",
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
          "is_trial_allowed": 1,
          "id": 1,
          "name": "Movie Ticket",
          "is_bundle": 0,
          "is_custom_bundle": 0,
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
      "cycle_products": "cycle_products6",
      "seasonal_products": "seasonal_products2",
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
    "alternative_payments6",
    "alternative_payments7",
    "alternative_payments8"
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
    "return_profiles4",
    "return_profiles5",
    "return_profiles6"
  ],
  "postback_profiles": [
    {
      "id": 222,
      "name": "name2",
      "type_id": 150,
      "url": "url6",
      "is_active": 242,
      "is_global": 132,
      "created_at": "created_at0",
      "updated_at": "updated_at8",
      "http_method": "http_method2",
      "type": "type8",
      "headers": [
        {
          "id": 1,
          "postback_id": 1,
          "key": "Header",
          "value": "Value",
          "created_by": 2,
          "updated_by": 0,
          "created_at": "2019-04-29 15:35:38",
          "updated_at": "2019-04-29 15:35:38",
          "deleted_at": "deleted_at0",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        }
      ],
      "campaigns": [
        "String4",
        "String5"
      ],
      "triggers": {
        "key0": 170,
        "key1": 169,
        "key2": 168
      },
      "trigger_type_id": 104,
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
      "updator": "updator8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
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

