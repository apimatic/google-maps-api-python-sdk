
# Place Autocomplete Term

*This model accepts additional fields of type Any.*

## Structure

`PlaceAutocompleteTerm`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `value` | `str` | Required | The text of the term. |
| `offset` | `float` | Required | Defines the start position of this term in the description, measured in Unicode characters |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "value": "value6",
  "offset": 244.56,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

