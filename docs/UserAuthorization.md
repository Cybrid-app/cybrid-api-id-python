# UserAuthorization


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**guid** | **str** | Auto-generated unique identifier for the authorization. | 
**user_guid** | **str** | Identifier of the user holding the authorization. | 
**email** | **str** | The user&#39;s email address. | 
**type** | **str** | What the authorization grants access to: an organization or a customer. | 
**organization_guid** | **str, none_type** | Identifier of the organization that owns the resource. | 
**bank_guid** | **str, none_type** | Identifier of the bank the customer belongs to. Only present for customer authorizations. | 
**customer_guid** | **str, none_type** | Identifier of the customer. Only present for customer authorizations. | 
**portal** | **str, none_type** | The portal the authorization routes the user to. Only present for customer authorizations. | 
**created_at** | **datetime** | ISO8601 datetime the record was created at. | 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


