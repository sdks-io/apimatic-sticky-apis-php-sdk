
# Data Copy Campaign

*This model accepts additional fields of type array.*

## Structure

`DataCopyCampaign`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `newCampaignId` | `int` | Required | - | getNewCampaignId(): int | setNewCampaignId(int newCampaignId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "new_campaign_id": 58,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

