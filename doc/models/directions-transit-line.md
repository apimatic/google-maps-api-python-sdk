
# Directions Transit Line

*This model accepts additional fields of type Any.*

## Structure

`DirectionsTransitLine`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agencies` | [`List[DirectionsTransitAgency]`](../../doc/models/directions-transit-agency.md) | Required | The transit agency (or agencies) that operates this transit line. |
| `color` | `str` | Optional | The color commonly used in signage for this line. |
| `name` | `str` | Required | The full name of this transit line, e.g. "8 Avenue Local". |
| `short_name` | `str` | Optional | The short name of this transit line. This will normally be a line number, such as "M7" or "355". |
| `text_color` | `str` | Optional | The color commonly used in signage for this line. |
| `url` | `str` | Optional | Contains the URL for this transit line as provided by the transit agency. |
| `icon` | `str` | Optional | Contains the URL for the icon associated with this line. |
| `vehicle` | [`DirectionsTransitVehicle`](../../doc/models/directions-transit-vehicle.md) | Optional | - |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "agencies": [
    {
      "name": "name8",
      "phone": "phone2",
      "url": "url2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "color": "#ce8e00",
  "name": "name0",
  "text_color": "#121212",
  "short_name": "short_name8",
  "url": "url4",
  "icon": "icon2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

