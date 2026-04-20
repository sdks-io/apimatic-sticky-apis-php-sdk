
# Get Campaigns

*This model accepts additional fields of type array.*

## Structure

`GetCampaigns`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetCampaigns[]`](../../doc/models/data-get-campaigns.md) | Required | - | getData(): array | setData(array data): void |
| `firstPageUrl` | `string` | Required | - | getFirstPageUrl(): string | setFirstPageUrl(string firstPageUrl): void |
| `from` | `int` | Required | - | getFrom(): int | setFrom(int from): void |
| `lastPage` | `int` | Required | - | getLastPage(): int | setLastPage(int lastPage): void |
| `lastPageUrl` | `string` | Required | - | getLastPageUrl(): string | setLastPageUrl(string lastPageUrl): void |
| `nextPageUrl` | `string` | Required | - | getNextPageUrl(): string | setNextPageUrl(string nextPageUrl): void |
| `path` | `string` | Required | - | getPath(): string | setPath(string path): void |
| `perPage` | `int` | Required | - | getPerPage(): int | setPerPage(int perPage): void |
| `prevPageUrl` | `?string` | Required | - | getPrevPageUrl(): ?string | setPrevPageUrl(?string prevPageUrl): void |
| `to` | `int` | Required | - | getTo(): int | setTo(int to): void |
| `total` | `int` | Required | - | getTotal(): int | setTotal(int total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "status4",
  "current_page": 92,
  "data": [
    {
      "is_active": 158,
      "id": 138,
      "is_archived": 204,
      "is_prepaid_blocked": 40,
      "is_custom_price_allowed": 118,
      "is_avs_enabled": 224,
      "is_collections_enabled": 122,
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
      "archived_at": "archived_at0",
      "name": "name0",
      "description": "description0",
      "pre_auth_amount": "pre_auth_amount4",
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
        "alternative_payments2",
        "alternative_payments3"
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
        "return_profiles0",
        "return_profiles1"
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
        }
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "first_page_url0",
  "from": 66,
  "last_page": 106,
  "last_page_url": "last_page_url4",
  "next_page_url": "next_page_url6",
  "path": "path6",
  "per_page": 186,
  "prev_page_url": "prev_page_url0",
  "to": 242,
  "total": 254,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

