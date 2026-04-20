
# Create Address with Custom Email

*This model accepts additional fields of type array.*

## Structure

`CreateAddressWithCustomEmail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `data` | [`DataCreateAddressWithCustomEmail`](../../doc/models/data-create-address-with-custom-email.md) | Required | - | getData(): DataCreateAddressWithCustomEmail | setData(DataCreateAddressWithCustomEmail data): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "data": {
    "id": 27051,
    "email": "tpollich@example.org",
    "origin_id": 0,
    "is_member": 0,
    "created_at": "2019-06-10 08:22:28",
    "custom_fields": [],
    "addresses": [
      {
        "id": 6,
        "first_name": "Herminia",
        "last_name": "Wilkinson",
        "email": "tpollich@example.org",
        "phone": "960-693-7552",
        "street": "9175 Corwin Expressway Fork",
        "street_2": "street_22",
        "city": "New Rosalia",
        "state": "RI",
        "zip": "92348-5904",
        "is_default": 0,
        "created_at": "2019-06-10 13:30:20",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": "deleted_at2",
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updator": "updator0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 7,
        "first_name": "Eugene",
        "last_name": "Stark",
        "email": "tpollich@example.org",
        "phone": "(595)770-9458",
        "street": "139 Pfeffer Green Station",
        "street_2": "street_22",
        "city": "New Pamela",
        "state": "MO",
        "zip": "57927",
        "is_default": 0,
        "created_at": "2019-06-10 13:31:28",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": "deleted_at2",
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updator": "updator0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 8,
        "first_name": "Ray",
        "last_name": "Zboncak",
        "email": "tpollich@example.org",
        "phone": "(874)963-3240",
        "street": "48294 Barton Pike Trace",
        "street_2": "street_22",
        "city": "Leanneside",
        "state": "NM",
        "zip": "48857",
        "is_default": 0,
        "created_at": "2019-06-10 13:32:43",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": "deleted_at2",
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updator": "updator0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 9,
        "first_name": "Liam",
        "last_name": "Cormier",
        "email": "tpollich@example.org",
        "phone": "1-701-593-2989",
        "street": "887 Konopelski Port Lock",
        "street_2": "street_22",
        "city": "South Ophelia",
        "state": "MO",
        "zip": "46431",
        "is_default": 0,
        "created_at": "2019-06-10 13:33:58",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": "deleted_at2",
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updator": "updator0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 10,
        "first_name": "Verona",
        "last_name": "Mosciski",
        "email": "tpollich@example.org",
        "phone": "7083276053",
        "street": "939 Kovacek Canyon Terrace",
        "street_2": "street_22",
        "city": "Maciburgh",
        "state": "OH",
        "zip": "46915",
        "is_default": 0,
        "created_at": "2019-06-10 13:42:08",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": "deleted_at2",
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updator": "updator0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 11,
        "first_name": "Priscilla",
        "last_name": "Beer",
        "email": "tpollich@example.org",
        "phone": "(349)563-8771",
        "street": "6835 Korey Mountains Row",
        "street_2": "street_22",
        "city": "West Meda",
        "state": "DC",
        "zip": "49153-8962",
        "is_default": 0,
        "created_at": "2019-06-10 13:56:07",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": "deleted_at2",
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updator": "updator0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 12,
        "first_name": "Zora",
        "last_name": "Eichmann",
        "email": "tpollich@example.org",
        "phone": "1-990-476-8259",
        "street": "7299 Hickle Extensions Vista",
        "street_2": "street_22",
        "city": "New Wiley",
        "state": "RI",
        "zip": "28016",
        "is_default": 0,
        "created_at": "2019-06-10 13:56:33",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": "deleted_at2",
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updator": "updator0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 13,
        "first_name": "Delphine",
        "last_name": "Conn",
        "email": "tpollich@example.org",
        "phone": "(639)470-8509",
        "street": "7422 Dare Dale Vista",
        "street_2": "street_22",
        "city": "Hudsonton",
        "state": "CT",
        "zip": "00502",
        "is_default": 0,
        "created_at": "2019-06-10 14:00:35",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": "deleted_at2",
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updator": "updator0",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "id": 14,
        "first_name": "Delphine",
        "last_name": "Conn",
        "email": "testing@test.com",
        "phone": "(639)470-8509",
        "street": "7422 Dare Dale Vista",
        "street_2": "street_22",
        "city": "Hudsonton",
        "state": "CT",
        "zip": "00502",
        "is_default": 1,
        "created_at": "2019-06-10 14:03:38",
        "updated_at": "2019-06-10 14:03:38",
        "deleted_at": "deleted_at2",
        "country": "US",
        "creator": {
          "department_id": 3,
          "id": 2,
          "is_active": 1,
          "name": "Senior Developer",
          "email": "developers@limelightcrm.com",
          "call_center_provider_id": 0,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "updator": "updator0",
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

