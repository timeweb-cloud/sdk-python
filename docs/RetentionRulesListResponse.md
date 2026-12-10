# RetentionRulesListResponse


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response_id** | **object** | ID запроса | [optional] 
**meta** | [**Meta1**](Meta1.md) |  | 
**is_syncing** | **object** | Признак выполняющейся синхронизации политик удаления | 
**retention_rules** | **object** | Список правил политики удаления | 

## Example

```python
from timeweb_cloud_api.models.retention_rules_list_response import RetentionRulesListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RetentionRulesListResponse from a JSON string
retention_rules_list_response_instance = RetentionRulesListResponse.from_json(json)
# print the JSON string representation of the object
print RetentionRulesListResponse.to_json()

# convert the object into a dict
retention_rules_list_response_dict = retention_rules_list_response_instance.to_dict()
# create an instance of RetentionRulesListResponse from a dict
retention_rules_list_response_form_dict = retention_rules_list_response.from_dict(retention_rules_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


