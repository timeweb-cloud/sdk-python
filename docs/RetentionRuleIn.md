# RetentionRuleIn


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **object** | ID существующего правила (опускается для нового правила) | [optional] 
**name** | **object** | Название правила | 
**all_repositories** | **object** | Применять правило ко всем репозиториям реестра | 
**repositories** | **object** | Список имён репозиториев (пустой, если all_repositories &#x3D; true) | 
**keep_last** | **object** | Количество последних образов, которые необходимо сохранить | [optional] 
**keep_within** | [**RetentionRulePeriod**](RetentionRulePeriod.md) |  | [optional] 
**protect_tags** | **object** | Список тегов, защищённых от удаления | 

## Example

```python
from timeweb_cloud_api.models.retention_rule_in import RetentionRuleIn

# TODO update the JSON string below
json = "{}"
# create an instance of RetentionRuleIn from a JSON string
retention_rule_in_instance = RetentionRuleIn.from_json(json)
# print the JSON string representation of the object
print RetentionRuleIn.to_json()

# convert the object into a dict
retention_rule_in_dict = retention_rule_in_instance.to_dict()
# create an instance of RetentionRuleIn from a dict
retention_rule_in_form_dict = retention_rule_in.from_dict(retention_rule_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


