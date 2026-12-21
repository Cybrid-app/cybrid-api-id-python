# Invitation


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**guid** | **str** | Auto-generated unique identifier for the invitation. | 
**type** | **str** | What the invitation grants access to: an organization or a customer. | 
**organization_guid** | **str** | Guid of the organization that owns the invitation. | 
**bank_guid** | **str, none_type** | Guid of the bank that owns the invitation. Only present for customer invitations. | 
**customer_guid** | **str, none_type** | Guid of the customer the invitation grants access to. Only present for customer invitations. | 
**portal** | **str, none_type** | Portal the invitation routes to. Individual customers use remittance and business customers use payments. | 
**email** | **str** | The lower-cased email address the invitation is for. | 
**state** | **str** | State of the invitation. | 
**expires_at** | **datetime** | ISO8601 datetime the invitation expires at. | 
**created_at** | **datetime** | ISO8601 datetime the record was created at. | 
**invite_url** | **str, none_type** | The link that redeems the invitation. Returned once, on creation, and never again. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


