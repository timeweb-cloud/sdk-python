# RetentionRulesResponse


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response_id** | **object** | ID запроса | [optional] 
**meta** | [**Meta1**](Meta1.md) |  | 
**retention_rules** | **object** | Список правил политики удаления | 

## Example

```python
from timeweb_cloud_api.models.retention_rules_response import RetentionRulesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RetentionRulesResponse from a JSON string
retention_rules_response_instance = RetentionRulesResponse.from_json(json)
# print the JSON string representation of the object
print RetentionRulesResponse.to_json()

# convert the object into a dict
retention_rules_response_dict = retention_rules_response_instance.to_dict()
# create an instance of RetentionRulesResponse from a dict
retention_rules_response_form_dict = retention_rules_response.from_dict(retention_rules_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


