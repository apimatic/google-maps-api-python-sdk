
# Directions Traffic Speed Entry

*This model accepts additional fields of type Any.*

## Structure

`DirectionsTrafficSpeedEntry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `speed_category` | `str` | Required | The current traffic/speed conditions on this portion of a path. |
| `offset_meters` | `float` | Required | The offset along the path (in meters) up to which this speed category is valid. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "speed_category": "speed_category6",
  "offset_meters": 251.06,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

