# PostBankApplication

Request body for bank application creation.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name for the bank application. | 
**expires_at** | **datetime** | ISO8601 datetime the application expires at; must be in the future. | 
**bank_guid** | **str** | Bank guid the application is associated to; required for organization tokens, ignored for bank tokens. | [optional] 
**ip_allowlist** | **[str]** | List of public IPv4 addresses or CIDR ranges to allowlist for API access. Required for production keys holding a fund-moving scope (trades, transfers, plans or executions). | [optional] 
**scopes** | **[str], none_type** | Scopes the application holds; defaults to every scope of a bank application. Cannot be changed after creation. Access tokens for the application can request only these scopes. | [optional] 
**any string name** | **bool, date, datetime, dict, float, int, list, str, none_type** | any string name can be used but the value must be the correct type | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


