
# Creator One of 0

*This model accepts additional fields of type array.*

## Structure

`CreatorOneOf0`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `departmentId` | `?int` | Optional | - | getDepartmentId(): ?int | setDepartmentId(?int departmentId): void |
| `id` | `?int` | Optional | - | getId(): ?int | setId(?int id): void |
| `isActive` | `?int` | Optional | - | getIsActive(): ?int | setIsActive(?int isActive): void |
| `name` | `?string` | Optional | - | getName(): ?string | setName(?string name): void |
| `email` | `?string` | Optional | - | getEmail(): ?string | setEmail(?string email): void |
| `callCenterProviderId` | `?int` | Optional | - | getCallCenterProviderId(): ?int | setCallCenterProviderId(?int callCenterProviderId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "department_id": 238,
  "id": 224,
  "is_active": 244,
  "name": "name8",
  "email": "email8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

