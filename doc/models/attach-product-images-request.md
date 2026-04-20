
# Attach Product Images Request

*This model accepts additional fields of type array.*

## Structure

`AttachProductImagesRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `imageIds` | array<int\|string> | Required | This is Array of a container for one-of cases. | getImageIds(): array | setImageIds(array imageIds): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "image_ids": [
    1,
    2,
    3,
    "43d3daf7-c069-40e8-9ab1-886b0a9a2a08"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

