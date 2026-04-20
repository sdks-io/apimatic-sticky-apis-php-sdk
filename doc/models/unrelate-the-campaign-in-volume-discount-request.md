
# Unrelate the Campaign in Volume Discount Request

*This model accepts additional fields of type array.*

## Structure

`UnrelateTheCampaignInVolumeDiscountRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isReplace` | `int` | Required | - | getIsReplace(): int | setIsReplace(int isReplace): void |
| `isAllCampaigns` | `bool` | Required | - | getIsAllCampaigns(): bool | setIsAllCampaigns(bool isAllCampaigns): void |
| `campaigns` | [`CampaignUnrelateTheCampaignInVolumeDiscountRequest[]`](../../doc/models/campaign-unrelate-the-campaign-in-volume-discount-request.md) | Required | - | getCampaigns(): array | setCampaigns(array campaigns): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_replace": 1,
  "is_all_campaigns": false,
  "campaigns": [
    {
      "id": 2417,
      "name": "Swapna Avalara V2",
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

