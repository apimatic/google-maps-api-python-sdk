
# Place Autocomplete Matched Substring

*This model accepts additional fields of type Any.*

## Structure

`PlaceAutocompleteMatchedSubstring`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `length` | `float` | Required | Length of the matched substring in the prediction result text. |
| `offset` | `float` | Required | Start location of the matched substring in the prediction result text. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "length": 32.78,
  "offset": 119.32,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

