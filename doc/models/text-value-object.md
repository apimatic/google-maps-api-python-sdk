
# Text Value Object

An object containing a numeric value and its formatted text representation.

*This model accepts additional fields of type Any.*

## Structure

`TextValueObject`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `text` | `str` | Required | String value. |
| `value` | `float` | Required | Numeric value. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "text": "text6",
  "value": 40.06,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

