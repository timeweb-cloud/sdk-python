# RetentionRuleOut


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **object** | ID правила | 
**registry_id** | **object** | ID реестра контейнеров | 
**name** | **object** | Название правила | 
**all_repositories** | **object** | Применять ко всем репозиториям | 
**repositories** | **object** | Список имён репозиториев | 
**keep_last** | **object** | Количество последних сохраняемых образов | 
**keep_within** | [**RetentionRulePeriod**](RetentionRulePeriod.md) |  | 
**protect_tags** | **object** | Список тегов, защищённых от удаления | 
**created_at** | **object** | Дата и время создания правила в формате ISO8601 | 
**updated_at** | **object** | Дата и время обновления правила в формате ISO8601 | 

## Example

```python
from timeweb_cloud_api.models.retention_rule_out import RetentionRuleOut

# TODO update the JSON string below
json = "{}"
# create an instance of RetentionRuleOut from a JSON string
retention_rule_out_instance = RetentionRuleOut.from_json(json)
# print the JSON string representation of the object
print RetentionRuleOut.to_json()

# convert the object into a dict
retention_rule_out_dict = retention_rule_out_instance.to_dict()
# create an instance of RetentionRuleOut from a dict
retention_rule_out_form_dict = retention_rule_out.from_dict(retention_rule_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


