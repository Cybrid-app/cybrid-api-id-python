# cybrid_api_id.AuthorizationsIdpApi

All URIs are relative to *https://id.sandbox.cybrid.app*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_authorizations**](AuthorizationsIdpApi.md#list_authorizations) | **GET** /api/authorizations | List Authorizations
[**remove_authorization**](AuthorizationsIdpApi.md#remove_authorization) | **DELETE** /api/authorizations/{guid} | Remove Authorization


# **list_authorizations**
> UserAuthorizationList list_authorizations()

List Authorizations

Retrieve a list of the authorizations users hold on resources you own.  Required scope: **authorizations:read**

### Example

* Bearer (JWT) Authentication (BearerAuth):
* OAuth Authentication (oauth2):

```python
import time
import cybrid_api_id
from cybrid_api_id.api import authorizations_idp_api
from cybrid_api_id.model.error_response import ErrorResponse
from cybrid_api_id.model.user_authorization_list import UserAuthorizationList
from pprint import pprint
# Defining the host is optional and defaults to https://id.sandbox.cybrid.app
# See configuration.py for a list of all supported configuration parameters.
configuration = cybrid_api_id.Configuration(
    host = "https://id.sandbox.cybrid.app"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = cybrid_api_id.Configuration(
    access_token = 'YOUR_BEARER_TOKEN'
)

# Configure OAuth2 access token for authorization: oauth2
configuration = cybrid_api_id.Configuration(
    host = "https://id.sandbox.cybrid.app"
)
configuration.access_token = 'YOUR_ACCESS_TOKEN'

# Enter a context with an instance of the API client
with cybrid_api_id.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = authorizations_idp_api.AuthorizationsIdpApi(api_client)
    page = ListRequestPage(0) # int | The page index to retrieve. (optional)
    per_page = ListRequestPerPage(1) # int | The number of entities per page to return. (optional)
    type = "organization" # str | What the authorizations grant access to. (optional)
    customer_guid = "customer_guid_example" # str | Comma separated customer guids to list authorizations for. (optional)
    bank_guid = "bank_guid_example" # str | Comma separated bank guids to list customer authorizations for. (optional)
    user_guid = "user_guid_example" # str | Comma separated user guids to list authorizations for. (optional)

    # example passing only required values which don't have defaults set
    # and optional values
    try:
        # List Authorizations
        api_response = api_instance.list_authorizations(page=page, per_page=per_page, type=type, customer_guid=customer_guid, bank_guid=bank_guid, user_guid=user_guid)
        pprint(api_response)
    except cybrid_api_id.ApiException as e:
        print("Exception when calling AuthorizationsIdpApi->list_authorizations: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| The page index to retrieve. | [optional]
 **per_page** | **int**| The number of entities per page to return. | [optional]
 **type** | **str**| What the authorizations grant access to. | [optional]
 **customer_guid** | **str**| Comma separated customer guids to list authorizations for. | [optional]
 **bank_guid** | **str**| Comma separated bank guids to list customer authorizations for. | [optional]
 **user_guid** | **str**| Comma separated user guids to list authorizations for. | [optional]

### Return type

[**UserAuthorizationList**](UserAuthorizationList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth), [oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | list authorizations |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **remove_authorization**
> remove_authorization(guid)

Remove Authorization

Removes a user's access to a resource you own and ends the sessions that access backs. Removing an authorization already removed succeeds.  Required scope: **authorizations:execute**

### Example

* Bearer (JWT) Authentication (BearerAuth):
* OAuth Authentication (oauth2):

```python
import time
import cybrid_api_id
from cybrid_api_id.api import authorizations_idp_api
from cybrid_api_id.model.error_response import ErrorResponse
from pprint import pprint
# Defining the host is optional and defaults to https://id.sandbox.cybrid.app
# See configuration.py for a list of all supported configuration parameters.
configuration = cybrid_api_id.Configuration(
    host = "https://id.sandbox.cybrid.app"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): BearerAuth
configuration = cybrid_api_id.Configuration(
    access_token = 'YOUR_BEARER_TOKEN'
)

# Configure OAuth2 access token for authorization: oauth2
configuration = cybrid_api_id.Configuration(
    host = "https://id.sandbox.cybrid.app"
)
configuration.access_token = 'YOUR_ACCESS_TOKEN'

# Enter a context with an instance of the API client
with cybrid_api_id.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = authorizations_idp_api.AuthorizationsIdpApi(api_client)
    guid = "guid_example" # str | Identifier for the authorization.

    # example passing only required values which don't have defaults set
    try:
        # Remove Authorization
        api_instance.remove_authorization(guid)
    except cybrid_api_id.ApiException as e:
        print("Exception when calling AuthorizationsIdpApi->remove_authorization: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **guid** | **str**| Identifier for the authorization. |

### Return type

void (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth), [oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Authorization removed |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

