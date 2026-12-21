# cybrid_api_id.InvitationsIdpApi

All URIs are relative to *https://id.sandbox.cybrid.app*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_invitation**](InvitationsIdpApi.md#create_invitation) | **POST** /api/invitations | Create invitation
[**delete_invitation**](InvitationsIdpApi.md#delete_invitation) | **DELETE** /api/invitations/{invitation_guid} | Revoke invitation
[**list_invitations**](InvitationsIdpApi.md#list_invitations) | **GET** /api/invitations | List invitations


# **create_invitation**
> Invitation create_invitation(post_invitation)

Create invitation

Invites an email address to the caller's organization or to one of its customers. Only organization callers may invite to the organization. Creates no user and no authorization: access is created when the invited user opens the link, signs in with the invited email and continues. The response is the same whether or not the email already has an account or access. The link is returned only here.  An individual customer is invited to the remittance portal and a business customer to the payments portal.  The access an invitation grants is fixed and not chosen by the caller. An organization invitation is read-only, and administrators raise the redeemed user's roles afterwards. A customer invitation carries the minimal scopes of its portal. Inviting the caller's own email is refused.  Required scope: **invitations:execute**

### Example

* Bearer (JWT) Authentication (BearerAuth):
* OAuth Authentication (oauth2):

```python
import time
import cybrid_api_id
from cybrid_api_id.api import invitations_idp_api
from cybrid_api_id.model.error_response import ErrorResponse
from cybrid_api_id.model.post_invitation import PostInvitation
from cybrid_api_id.model.invitation import Invitation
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
    api_instance = invitations_idp_api.InvitationsIdpApi(api_client)
    post_invitation = PostInvitation(
        type="organization",
        customer_guid="customer_guid_example",
        email="email_example",
        expires_in=3600,
    ) # PostInvitation | 

    # example passing only required values which don't have defaults set
    try:
        # Create invitation
        api_response = api_instance.create_invitation(post_invitation)
        pprint(api_response)
    except cybrid_api_id.ApiException as e:
        print("Exception when calling InvitationsIdpApi->create_invitation: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **post_invitation** | [**PostInvitation**](PostInvitation.md)|  |

### Return type

[**Invitation**](Invitation.md)

### Authorization

[BearerAuth](../README.md#BearerAuth), [oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Invitation created |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Content |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_invitation**
> delete_invitation(invitation_guid)

Revoke invitation

Kills the link of an invitation that has not been redeemed. The invitation is kept, as revoked, so repeating the request is safe. Access an invitation already granted is removed through the authorization instead.  Required scope: **invitations:execute**

### Example

* Bearer (JWT) Authentication (BearerAuth):
* OAuth Authentication (oauth2):

```python
import time
import cybrid_api_id
from cybrid_api_id.api import invitations_idp_api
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
    api_instance = invitations_idp_api.InvitationsIdpApi(api_client)
    invitation_guid = "invitation_guid_example" # str | Identifier for the invitation.

    # example passing only required values which don't have defaults set
    try:
        # Revoke invitation
        api_instance.delete_invitation(invitation_guid)
    except cybrid_api_id.ApiException as e:
        print("Exception when calling InvitationsIdpApi->delete_invitation: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **invitation_guid** | **str**| Identifier for the invitation. |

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
**204** | Invitation revoked |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_invitations**
> InvitationList list_invitations()

List invitations

Retrieves the invitations of the caller: a bank key sees its bank's and an organization its own. The invitation link is never returned.  Required scope: **invitations:read**

### Example

* Bearer (JWT) Authentication (BearerAuth):
* OAuth Authentication (oauth2):

```python
import time
import cybrid_api_id
from cybrid_api_id.api import invitations_idp_api
from cybrid_api_id.model.error_response import ErrorResponse
from cybrid_api_id.model.invitation_list import InvitationList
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
    api_instance = invitations_idp_api.InvitationsIdpApi(api_client)
    page = ListRequestPage(0) # int | The page index to retrieve. (optional)
    per_page = ListRequestPerPage(1) # int | The number of entities per page to return. (optional)
    type = "organization" # str | What the invitations grant access to. (optional)
    customer_guid = "customer_guid_example" # str | Comma separated customer guids to list invitations for. (optional)
    state = "pending" # str | State of the invitations. (optional)

    # example passing only required values which don't have defaults set
    # and optional values
    try:
        # List invitations
        api_response = api_instance.list_invitations(page=page, per_page=per_page, type=type, customer_guid=customer_guid, state=state)
        pprint(api_response)
    except cybrid_api_id.ApiException as e:
        print("Exception when calling InvitationsIdpApi->list_invitations: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| The page index to retrieve. | [optional]
 **per_page** | **int**| The number of entities per page to return. | [optional]
 **type** | **str**| What the invitations grant access to. | [optional]
 **customer_guid** | **str**| Comma separated customer guids to list invitations for. | [optional]
 **state** | **str**| State of the invitations. | [optional]

### Return type

[**InvitationList**](InvitationList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth), [oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | list invitations |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

