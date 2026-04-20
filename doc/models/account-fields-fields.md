
# Account Fields Fields

*This model accepts additional fields of type array.*

## Structure

`AccountFieldsFields`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `signatureKey` | `string` | Required | - | getSignatureKey(): string | setSignatureKey(string signatureKey): void |
| `voidPreAuth` | `int` | Required | - | getVoidPreAuth(): int | setVoidPreAuth(int voidPreAuth): void |
| `usePreAuthFilter` | `int` | Required | - | getUsePreAuthFilter(): int | setUsePreAuthFilter(int usePreAuthFilter): void |
| `transKey` | `string` | Required | - | getTransKey(): string | setTransKey(string transKey): void |
| `testMode` | `int` | Required | - | getTestMode(): int | setTestMode(int testMode): void |
| `captureOnShipment` | `int` | Required | - | getCaptureOnShipment(): int | setCaptureOnShipment(int captureOnShipment): void |
| `apiLogin` | `string` | Required | - | getApiLogin(): string | setApiLogin(string apiLogin): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "signature_key": "7FFC9EUIS787HKS008978721C68353ECC2306D79A2B74B7D9029FB7AC72687DA38BBDACA27F7D101508AE7CE2FB65A8C3325781403EC527",
  "void_pre_auth": 0,
  "use_pre_auth_filter": 0,
  "trans_key": "12312dasdvVVV",
  "test_mode": 1,
  "capture_on_shipment": 1,
  "api_login": "123123adNN",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

