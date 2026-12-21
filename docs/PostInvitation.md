# PostInvitation

Request body for invitation creation.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | What the invitation grants access to: the caller&#39;s organization, or one of its customers. Only organization callers may invite to the organization. | 
**email** | **str** | The email address the invitation is for. | 
**customer_guid** | **str, none_type** | Guid of the customer to invite to. Required when type is customer. | [optional] 
**expires_in** | **int, none_type** | Seconds until the invitation expires. Defaults to the maximum. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


