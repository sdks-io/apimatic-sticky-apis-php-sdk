
# Add Product with Attributes Autocreate Variants

*This model accepts additional fields of type array.*

## Structure

`AddProductWithAttributesAutocreateVariants`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataAddProductWithAttributesAutocreateVariants`](../../doc/models/data-add-product-with-attributes-autocreate-variants.md) | Required | - | getData(): DataAddProductWithAttributesAutocreateVariants | setData(DataAddProductWithAttributesAutocreateVariants data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "is_shippable": 1,
    "tax_code": "tax_code8",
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
    "bundle_type": "bundle_type6",
    "price_type": "price_type6",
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

