
# Data Add Product with Attributes Autocreate Variants

*This model accepts additional fields of type array.*

## Structure

`DataAddProductWithAttributesAutocreateVariants`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isShippable` | `int` | Required | - | getIsShippable(): int | setIsShippable(int isShippable): void |
| `taxCode` | `?string` | Required | - | getTaxCode(): ?string | setTaxCode(?string taxCode): void |
| `isLicensed` | `int` | Required | - | getIsLicensed(): int | setIsLicensed(int isLicensed): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `description` | `string` | Required | - | getDescription(): string | setDescription(string description): void |
| `sku` | `string` | Required | - | getSku(): string | setSku(string sku): void |
| `price` | `string` | Required | - | getPrice(): string | setPrice(string price): void |
| `weight` | `int` | Required | - | getWeight(): int | setWeight(int weight): void |
| `declaredValue` | `string` | Required | - | getDeclaredValue(): string | setDeclaredValue(string declaredValue): void |
| `restockingFee` | `string` | Required | - | getRestockingFee(): string | setRestockingFee(string restockingFee): void |
| `costOfGoods` | `string` | Required | - | getCostOfGoods(): string | setCostOfGoods(string costOfGoods): void |
| `maxQuantity` | `int` | Required | - | getMaxQuantity(): int | setMaxQuantity(int maxQuantity): void |
| `createdAt` | [`CreatedAt`](../../doc/models/created-at.md) | Required | - | getCreatedAt(): CreatedAt | setCreatedAt(CreatedAt createdAt): void |
| `updatedAt` | [`UpdatedAtData`](../../doc/models/updated-at-data.md) | Required | - | getUpdatedAt(): UpdatedAtData | setUpdatedAt(UpdatedAtData updatedAt): void |
| `customFields` | `string[]` | Required | - | getCustomFields(): array | setCustomFields(array customFields): void |
| `vertical` | `string[]` | Required | - | getVertical(): array | setVertical(array vertical): void |
| `categoryId` | `int` | Required | - | getCategoryId(): int | setCategoryId(int categoryId): void |
| `isBundle` | `int` | Required | - | getIsBundle(): int | setIsBundle(int isBundle): void |
| `isCustomBundle` | `int` | Required | - | getIsCustomBundle(): int | setIsCustomBundle(int isCustomBundle): void |
| `shippingRestrictions` | `string[]` | Required | - | getShippingRestrictions(): array | setShippingRestrictions(array shippingRestrictions): void |
| `weightUnit` | [`WeightUnit`](../../doc/models/weight-unit.md) | Required | - | getWeightUnit(): WeightUnit | setWeightUnit(WeightUnit weightUnit): void |
| `bundleType` | `?string` | Required | - | getBundleType(): ?string | setBundleType(?string bundleType): void |
| `priceType` | `?string` | Required | - | getPriceType(): ?string | setPriceType(?string priceType): void |
| `bundleChildren` | `string[]` | Required | - | getBundleChildren(): array | setBundleChildren(array bundleChildren): void |
| `attributes` | [`AttributeData2[]`](../../doc/models/attribute-data-2.md) | Required | - | getAttributes(): array | setAttributes(array attributes): void |
| `variants` | [`VariantData[]`](../../doc/models/variant-data.md) | Required | - | getVariants(): array | setVariants(array variants): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_shippable": 1,
  "tax_code": "tax_code6",
  "is_licensed": 0,
  "id": 50,
  "name": "Adding Example Product",
  "description": "Describe me in just a few words please.",
  "sku": "ABC1234343433",
  "price": "999.9900",
  "weight": 0,
  "declared_value": "0.00",
  "restocking_fee": "0.00",
  "cost_of_goods": "0.00",
  "max_quantity": 10,
  "created_at": {
    "date": "2020-02-11 12:31:41.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "updated_at": {
    "date": "2020-02-11 12:31:42.000000",
    "timezone_type": 3,
    "timezone": "America/New_York",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "custom_fields": [],
  "vertical": [],
  "category_id": 1,
  "is_bundle": 0,
  "is_custom_bundle": 0,
  "shipping_restrictions": [],
  "weight_unit": {
    "id": 1,
    "name": "ounces",
    "abbreviation": "oz",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "bundle_type": "bundle_type4",
  "price_type": "price_type4",
  "bundle_children": [],
  "attributes": [
    {
      "id": 139,
      "name": "Brand",
      "options": [
        {
          "id": 140,
          "name": "NIKE",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": 141,
          "name": "ReeBok",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": 142,
          "name": "PuMa",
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
    },
    {
      "id": 143,
      "name": "Color",
      "options": [
        {
          "id": 144,
          "name": "ReD",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": 145,
          "name": "GrEeN",
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        {
          "id": 146,
          "name": "bLuE",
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
  "variants": [
    {
      "id": 151,
      "price": "price0",
      "quantity": "quantity8",
      "weight": "weight8",
      "sku_num": "ABC1234343433-1",
      "attributes": [
        {
          "attribute": {
            "id": 139,
            "name": "Brand",
            "option": {
              "id": 140,
              "name": "NIKE",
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
        },
        {
          "attribute": {
            "id": 143,
            "name": "Color",
            "option": {
              "id": 144,
              "name": "ReD",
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
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 152,
      "price": "price0",
      "quantity": "quantity8",
      "weight": "weight8",
      "sku_num": "ABC1234343433-2",
      "attributes": [
        {
          "attribute": {
            "id": 139,
            "name": "Brand",
            "option": {
              "id": 141,
              "name": "ReeBok",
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
        },
        {
          "attribute": {
            "id": 143,
            "name": "Color",
            "option": {
              "id": 144,
              "name": "ReD",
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
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 153,
      "price": "price0",
      "quantity": "quantity8",
      "weight": "weight8",
      "sku_num": "ABC1234343433-3",
      "attributes": [
        {
          "attribute": {
            "id": 139,
            "name": "Brand",
            "option": {
              "id": 142,
              "name": "PuMa",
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
        },
        {
          "attribute": {
            "id": 143,
            "name": "Color",
            "option": {
              "id": 144,
              "name": "ReD",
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
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 154,
      "price": "price0",
      "quantity": "quantity8",
      "weight": "weight8",
      "sku_num": "ABC1234343433-4",
      "attributes": [
        {
          "attribute": {
            "id": 139,
            "name": "Brand",
            "option": {
              "id": 140,
              "name": "NIKE",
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
        },
        {
          "attribute": {
            "id": 143,
            "name": "Color",
            "option": {
              "id": 145,
              "name": "GrEeN",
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
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 155,
      "price": "price0",
      "quantity": "quantity8",
      "weight": "weight8",
      "sku_num": "ABC1234343433-5",
      "attributes": [
        {
          "attribute": {
            "id": 139,
            "name": "Brand",
            "option": {
              "id": 141,
              "name": "ReeBok",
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
        },
        {
          "attribute": {
            "id": 143,
            "name": "Color",
            "option": {
              "id": 145,
              "name": "GrEeN",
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
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 156,
      "price": "price0",
      "quantity": "quantity8",
      "weight": "weight8",
      "sku_num": "ABC1234343433-6",
      "attributes": [
        {
          "attribute": {
            "id": 139,
            "name": "Brand",
            "option": {
              "id": 142,
              "name": "PuMa",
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
        },
        {
          "attribute": {
            "id": 143,
            "name": "Color",
            "option": {
              "id": 145,
              "name": "GrEeN",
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
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 157,
      "price": "price0",
      "quantity": "quantity8",
      "weight": "weight8",
      "sku_num": "ABC1234343433-7",
      "attributes": [
        {
          "attribute": {
            "id": 139,
            "name": "Brand",
            "option": {
              "id": 140,
              "name": "NIKE",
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
        },
        {
          "attribute": {
            "id": 143,
            "name": "Color",
            "option": {
              "id": 146,
              "name": "bLuE",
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
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 158,
      "price": "price0",
      "quantity": "quantity8",
      "weight": "weight8",
      "sku_num": "ABC1234343433-8",
      "attributes": [
        {
          "attribute": {
            "id": 139,
            "name": "Brand",
            "option": {
              "id": 141,
              "name": "ReeBok",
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
        },
        {
          "attribute": {
            "id": 143,
            "name": "Color",
            "option": {
              "id": 146,
              "name": "bLuE",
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
      ],
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 159,
      "price": "price0",
      "quantity": "quantity8",
      "weight": "weight8",
      "sku_num": "ABC1234343433-9",
      "attributes": [
        {
          "attribute": {
            "id": 139,
            "name": "Brand",
            "option": {
              "id": 142,
              "name": "PuMa",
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
        },
        {
          "attribute": {
            "id": 143,
            "name": "Color",
            "option": {
              "id": 146,
              "name": "bLuE",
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
      ],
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

