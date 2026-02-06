
# Custom Query Parameter



Documentation for accessing and setting credentials for ApiKeyAuth.

## Auth Credentials

| Name | Type | Description | Getter |
|  --- | --- | --- | --- |
| key | `str` | - | `key` |



**Note:** Auth credentials can be set using `CustomQueryAuthenticationCredentials` object, passed in as named parameter `custom_query_authentication_credentials` in the client initialization.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```python
from googlemapsplatform.googlemapsplatform_client import GooglemapsplatformClient
from googlemapsplatform.http.auth.custom_query_authentication import CustomQueryAuthenticationCredentials

client = GooglemapsplatformClient(
    custom_query_authentication_credentials=CustomQueryAuthenticationCredentials(
        key='key'
    )
)
```


