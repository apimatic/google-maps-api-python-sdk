
# Fare

The total fare for the route.

```
{
  "currency" : "USD",
  "value" : 6,
  "text" : "$6.00"
}
```

*This model accepts additional fields of type Any.*

## Structure

`Fare`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency` | `str` | Required | An [ISO 4217 currency code](https://en.wikipedia.org/wiki/ISO_4217) indicating the currency that the amount is expressed in. |
| `value` | `float` | Required | The total fare amount, in the currency specified. |
| `text` | `str` | Required | The total fare amount, formatted in the requested language. |
| `additional_properties` | `Dict[str, Any]` | Optional | - |

## Example (as JSON)

```json
{
  "currency": "USD",
  "value": 233.4,
  "text": "$6.00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

