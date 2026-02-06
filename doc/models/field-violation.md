
# Field Violation

*This model accepts additional fields of type Any.*

## Structure

`FieldViolation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `str` | Required | The name of the invalid field. |
| `description` | `str` | Required | A short description of the error. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "field": "field8",
  "description": "description4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

