
# Updator Coupon Profile

*This model accepts additional fields of type array.*

## Structure

`UpdatorCouponProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `departmentId` | `int` | Required | - | getDepartmentId(): int | setDepartmentId(int departmentId): void |
| `id` | `int` | Required | - | getId(): int | setId(int id): void |
| `isActive` | `int` | Required | - | getIsActive(): int | setIsActive(int isActive): void |
| `name` | `string` | Required | - | getName(): string | setName(string name): void |
| `email` | `string` | Required | - | getEmail(): string | setEmail(string email): void |
| `callCenterProviderId` | `int` | Required | - | getCallCenterProviderId(): int | setCallCenterProviderId(int callCenterProviderId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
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
}
```

