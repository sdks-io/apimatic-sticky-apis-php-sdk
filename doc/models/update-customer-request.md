
# Update Customer Request

*This model accepts additional fields of type array.*

## Structure

`UpdateCustomerRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `dob` | `string` | Required | - | getDob(): string | setDob(string dob): void |
| `gender` | `string` | Required | - | getGender(): string | setGender(string gender): void |
| `email` | `string` | Required | - | getEmail(): string | setEmail(string email): void |
| `phone` | `string` | Required | - | getPhone(): string | setPhone(string phone): void |
| `firstName` | `string` | Required | - | getFirstName(): string | setFirstName(string firstName): void |
| `lastName` | `string` | Required | - | getLastName(): string | setLastName(string lastName): void |
| `nickName` | `string` | Required | - | getNickName(): string | setNickName(string nickName): void |
| `taxExemption` | `string` | Required | - | getTaxExemption(): string | setTaxExemption(string taxExemption): void |
| `customFields` | [`CustomFieldUpdateCustomerRequest[]`](../../doc/models/custom-field-update-customer-request.md) | Required | - | getCustomFields(): array | setCustomFields(array customFields): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "dob": "1982-02-09",
  "gender": "m",
  "email": "email11@ok.com",
  "phone": "8135551212",
  "first_name": "Updated",
  "last_name": "Customer",
  "nick_name": "updateddoe",
  "tax_exemption": "2",
  "custom_fields": [
    {
      "id": 1,
      "value": "Manchester City",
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

