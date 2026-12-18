# ErrorResponseDetails

Fields specific to the message code. May be absent or empty. Optional when message_code is invalid_subject or message_code is idempotency_key_not_replayable.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allowed_values** | **[str]** | The values accepted, any one of which is enough. Optional when message_code is invalid_subject. | [optional] 
**resource_guid** | **str** | The guid of the existing resource. Optional when message_code is idempotency_key_not_replayable. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


