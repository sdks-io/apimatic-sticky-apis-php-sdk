
# Pivot

*This model accepts additional fields of type array.*

## Structure

`Pivot`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `campaignId` | `int` | Required | - | getCampaignId(): int | setCampaignId(int campaignId): void |
| `offerId` | `int` | Required | - | getOfferId(): int | setOfferId(int offerId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "campaign_id": 36,
  "offer_id": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

