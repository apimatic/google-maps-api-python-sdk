
# Nearest Roads Error

*This model accepts additional fields of type Any.*

## Structure

`NearestRoadsError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `float` | Required | This is the same as the HTTP status of the response. |
| `message` | `str` | Required | A short description of the error. |
| `status` | `str` | Required | An error such as `INVALID_ARGUMENT`. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "code": 229.44,
  "message": "message6",
  "status": "status2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

