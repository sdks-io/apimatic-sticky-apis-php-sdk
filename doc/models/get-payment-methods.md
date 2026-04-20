
# Get Payment Methods

*This model accepts additional fields of type array.*

## Structure

`GetPaymentMethods`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | - | getStatus(): string | setStatus(string status): void |
| `currentPage` | `int` | Required | - | getCurrentPage(): int | setCurrentPage(int currentPage): void |
| `data` | [`DataGetPaymentMethods[]`](../../doc/models/data-get-payment-methods.md) | Required | - | getData(): array | setData(array data): void |
| `firstPageUrl` | `string` | Required | - | getFirstPageUrl(): string | setFirstPageUrl(string firstPageUrl): void |
| `from` | `int` | Required | - | getFrom(): int | setFrom(int from): void |
| `lastPage` | `int` | Required | - | getLastPage(): int | setLastPage(int lastPage): void |
| `lastPageUrl` | `string` | Required | - | getLastPageUrl(): string | setLastPageUrl(string lastPageUrl): void |
| `nextPageUrl` | `?string` | Required | - | getNextPageUrl(): ?string | setNextPageUrl(?string nextPageUrl): void |
| `path` | `string` | Required | - | getPath(): string | setPath(string path): void |
| `perPage` | `int` | Required | - | getPerPage(): int | setPerPage(int perPage): void |
| `prevPageUrl` | `?string` | Required | - | getPrevPageUrl(): ?string | setPrevPageUrl(?string prevPageUrl): void |
| `to` | `int` | Required | - | getTo(): int | setTo(int to): void |
| `total` | `int` | Required | - | getTotal(): int | setTotal(int total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "status": "SUCCESS",
  "current_page": 1,
  "data": [
    {
      "id": 1,
      "name": "ali_pay",
      "description": "AliPay",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 2,
      "name": "amazonpay",
      "description": "AmazonPay",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 3,
      "name": "amex",
      "description": "American Express",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 4,
      "name": "applepay",
      "description": "Apple Pay",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 5,
      "name": "argen_card",
      "description": "ArgenCard",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 6,
      "name": "aura",
      "description": "Aura",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 7,
      "name": "autogiro",
      "description": "Autogiro",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 8,
      "name": "bacs",
      "description": "Bacs",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 9,
      "name": "banamex",
      "description": "Banamex",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 10,
      "name": "banco_brazil",
      "description": "Banco do Brasil",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 11,
      "name": "banco_brazil_tef",
      "description": "Banco do Brasil Bank Transfer",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 12,
      "name": "banco_chile",
      "description": "Banco de Chile",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 13,
      "name": "banco_occidente",
      "description": "Banco de Occidente",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 14,
      "name": "banrisul_tef",
      "description": "Banrisul Bank Transfer",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 15,
      "name": "becs",
      "description": "BECS",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 16,
      "name": "becsnz",
      "description": "BECS NZ",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 17,
      "name": "betalingsservice",
      "description": "Betalingsservice",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 18,
      "name": "bitcoin_pg",
      "description": "Bitcoin Paygate",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 19,
      "name": "boleto",
      "description": "Boleto",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 20,
      "name": "boleto_banco_do_bras",
      "description": "Boleto Banco do Brasil",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 21,
      "name": "boleto_bradesco",
      "description": "Boleto Bradesco",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 22,
      "name": "boleto_caixa_eco_fed",
      "description": "Boleto Caixa Economica Federal",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 23,
      "name": "boleto_hsbc",
      "description": "Boleto HSBC",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 24,
      "name": "boleto_itau",
      "description": "Boleto Itau",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 25,
      "name": "boltpay",
      "description": "BoltPay",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 26,
      "name": "bp_boleto",
      "description": "BrazilPay Boleto Bancario",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 27,
      "name": "bradesco_tef",
      "description": "Bradesco Bank Transfer",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 28,
      "name": "brazilpay",
      "description": "BrazilPay Bank Transfer",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 29,
      "name": "brazil_charge_card",
      "description": "BrazilPay Charge Card",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 30,
      "name": "cashu",
      "description": "CashU",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 31,
      "name": "checking",
      "description": "Check",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 32,
      "name": "cielo_amex",
      "description": "Cielo Amex",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 33,
      "name": "cielo_diners",
      "description": "Cielo Diners",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 34,
      "name": "cielo_elo",
      "description": "Cielo Elo",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 35,
      "name": "cielo_mastercard",
      "description": "Cielo Mastercard",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 36,
      "name": "cielo_visa",
      "description": "Cielo Visa",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 37,
      "name": "coinz",
      "description": "mCoinz",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 38,
      "name": "diners",
      "description": "Diners",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 39,
      "name": "direct_payeu",
      "description": "DirectPayEU",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 40,
      "name": "discover",
      "description": "Discover",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 41,
      "name": "ebanxaccount",
      "description": "EBANX Account",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 42,
      "name": "eb_boleto_bancario",
      "description": "Boleto Bancario EBANX",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 43,
      "name": "eft_germany",
      "description": "ELV",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 44,
      "name": "elo",
      "description": "ELO",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 45,
      "name": "eps",
      "description": "EPS",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 46,
      "name": "eurodebit",
      "description": "EuroDebit",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 47,
      "name": "giro",
      "description": "Giro",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 48,
      "name": "giropay",
      "description": "Giropay",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 49,
      "name": "gocoin",
      "description": "GoCoin",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 50,
      "name": "hipercard",
      "description": "Hipercard",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 51,
      "name": "icepay",
      "description": "IcePay",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 52,
      "name": "ideal",
      "description": "iDEAL",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 53,
      "name": "itau_tef",
      "description": "Itau Bank Transfer",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 54,
      "name": "maestro",
      "description": "Maestro",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 55,
      "name": "master",
      "description": "Master Card",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 56,
      "name": "mistercash",
      "description": "MisterCash",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 57,
      "name": "my_bank",
      "description": "MyBank",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 58,
      "name": "offline",
      "description": "Offline Payment",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 59,
      "name": "pad",
      "description": "PAD",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 60,
      "name": "paypal",
      "description": "PayPal",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 61,
      "name": "pay_safe",
      "description": "PaySafe",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 62,
      "name": "pay_u_boleto",
      "description": "Boleto Bancario",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 63,
      "name": "poli",
      "description": "POLi",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 64,
      "name": "przelewy24",
      "description": "Przelewy24",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 65,
      "name": "qiwi",
      "description": "Qiwi",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 66,
      "name": "redecard_webs_master",
      "description": "Redecard Webservice Mastercard",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 67,
      "name": "redecard_webs_visa",
      "description": "Redecard Webservice Visa",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 68,
      "name": "safetypay",
      "description": "SafetyPay",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 69,
      "name": "sepa",
      "description": "SEPA",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 70,
      "name": "sofort_uberweisung",
      "description": "SOFORT Uberweisung",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 71,
      "name": "solo",
      "description": "Solo",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 72,
      "name": "switch",
      "description": "Switch",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 73,
      "name": "teleingreso",
      "description": "Teleingreso",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 74,
      "name": "tenpay",
      "description": "TenPay",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 75,
      "name": "trustpay",
      "description": "TrustPay",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 76,
      "name": "union_pay",
      "description": "UnionPay",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 77,
      "name": "verkkopankki",
      "description": "Verkkopankki",
      "is_cc_brand": 0,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 78,
      "name": "visa",
      "description": "Visa",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": 79,
      "name": "jcb",
      "description": "JCB",
      "is_cc_brand": 1,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "first_page_url": "http://wade.dev2.limelightcrm.com/168998116/api/campaigns/payment_methods?page=1",
  "from": 1,
  "last_page": 1,
  "last_page_url": "http://wade.dev2.limelightcrm.com/168998116/api/campaigns/payment_methods?page=1",
  "next_page_url": "next_page_url2",
  "path": "http://wade.dev2.limelightcrm.com/168998116/api/campaigns/payment_methods",
  "per_page": 100,
  "prev_page_url": "prev_page_url4",
  "to": 79,
  "total": 79,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

