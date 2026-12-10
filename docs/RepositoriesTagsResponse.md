# RepositoriesTagsResponse


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response_id** | **object** | ID запроса | [optional] 
**meta** | [**Meta1**](Meta1.md) |  | 
**container_registry_repositories_tags** | **object** | Список репозиториев и их тегов | 

## Example

```python
from timeweb_cloud_api.models.repositories_tags_response import RepositoriesTagsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RepositoriesTagsResponse from a JSON string
repositories_tags_response_instance = RepositoriesTagsResponse.from_json(json)
# print the JSON string representation of the object
print RepositoriesTagsResponse.to_json()

# convert the object into a dict
repositories_tags_response_dict = repositories_tags_response_instance.to_dict()
# create an instance of RepositoriesTagsResponse from a dict
repositories_tags_response_form_dict = repositories_tags_response.from_dict(repositories_tags_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


