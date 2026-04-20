
# Representment

*This model accepts additional fields of type array.*

## Structure

`Representment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `providerTransactionId` | `string` | Required | - | getProviderTransactionId(): string | setProviderTransactionId(string providerTransactionId): void |
| `providerMid` | `string` | Required | - | getProviderMid(): string | setProviderMid(string providerMid): void |
| `providerAlias` | `string` | Required | - | getProviderAlias(): string | setProviderAlias(string providerAlias): void |
| `gatewayId` | `int` | Required | - | getGatewayId(): int | setGatewayId(int gatewayId): void |
| `orderId` | `string` | Required | - | getOrderId(): string | setOrderId(string orderId): void |
| `reasonCode` | `string` | Required | - | getReasonCode(): string | setReasonCode(string reasonCode): void |
| `reasonCategory` | `string` | Required | - | getReasonCategory(): string | setReasonCategory(string reasonCategory): void |
| `caseNumber` | `string` | Required | - | getCaseNumber(): string | setCaseNumber(string caseNumber): void |
| `postedDateIn` | `string` | Required | - | getPostedDateIn(): string | setPostedDateIn(string postedDateIn): void |
| `transactionDateIn` | `string` | Required | - | getTransactionDateIn(): string | setTransactionDateIn(string transactionDateIn): void |
| `disputeAmount` | `int` | Required | - | getDisputeAmount(): int | setDisputeAmount(int disputeAmount): void |
| `firstName` | `string` | Required | - | getFirstName(): string | setFirstName(string firstName): void |
| `lastName` | `string` | Required | - | getLastName(): string | setLastName(string lastName): void |
| `billingAddress1` | `string` | Required | - | getBillingAddress1(): string | setBillingAddress1(string billingAddress1): void |
| `billingCity` | `string` | Required | - | getBillingCity(): string | setBillingCity(string billingCity): void |
| `billingState` | `string` | Required | - | getBillingState(): string | setBillingState(string billingState): void |
| `billingZip` | `string` | Required | - | getBillingZip(): string | setBillingZip(string billingZip): void |
| `currency` | `string` | Required | - | getCurrency(): string | setCurrency(string currency): void |
| `ipAddress` | `string` | Required | - | getIpAddress(): string | setIpAddress(string ipAddress): void |
| `providerStatus` | `string` | Required | - | getProviderStatus(): string | setProviderStatus(string providerStatus): void |
| `providerVerdict` | `string` | Required | - | getProviderVerdict(): string | setProviderVerdict(string providerVerdict): void |
| `caseType` | `string` | Required | - | getCaseType(): string | setCaseType(string caseType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "provider_transaction_id": "123abc",
  "provider_mid": "mid123",
  "provider_alias": "Alias",
  "gateway_id": 123,
  "order_id": "sticky orders_id",
  "reason_code": "21asc",
  "reason_category": "category",
  "case_number": "123abc",
  "posted_date_in": "2022-01-23",
  "transaction_date_in": "2022-01-22",
  "dispute_amount": 12,
  "first_name": "John",
  "last_name": "Doe",
  "billing_address_1": "123 Street",
  "billing_city": "Tampa",
  "billing_state": "Florida",
  "billing_zip": "33584",
  "currency": "USD",
  "ip_address": "255.255.255.255",
  "provider_status": "Created",
  "provider_verdict": "Accepted",
  "case_type": "Type",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

