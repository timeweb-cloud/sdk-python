# GcScansListResponse


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response_id** | **object** | ID запроса | [optional] 
**meta** | [**Meta2**](Meta2.md) |  | 
**is_running** | **object** | Признак выполняющегося в данный момент сканирования реестра | 
**gc_scans** | **object** | Список завершённых ручных сканирований реестра | 

## Example

```python
from timeweb_cloud_api.models.gc_scans_list_response import GcScansListResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GcScansListResponse from a JSON string
gc_scans_list_response_instance = GcScansListResponse.from_json(json)
# print the JSON string representation of the object
print GcScansListResponse.to_json()

# convert the object into a dict
gc_scans_list_response_dict = gc_scans_list_response_instance.to_dict()
# create an instance of GcScansListResponse from a dict
gc_scans_list_response_form_dict = gc_scans_list_response.from_dict(gc_scans_list_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


