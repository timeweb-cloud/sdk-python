# StartGcScanResponse


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response_id** | **object** | ID запроса | [optional] 
**is_running** | **object** | Признак выполняющегося сканирования реестра | 

## Example

```python
from timeweb_cloud_api.models.start_gc_scan_response import StartGcScanResponse

# TODO update the JSON string below
json = "{}"
# create an instance of StartGcScanResponse from a JSON string
start_gc_scan_response_instance = StartGcScanResponse.from_json(json)
# print the JSON string representation of the object
print StartGcScanResponse.to_json()

# convert the object into a dict
start_gc_scan_response_dict = start_gc_scan_response_instance.to_dict()
# create an instance of StartGcScanResponse from a dict
start_gc_scan_response_form_dict = start_gc_scan_response.from_dict(start_gc_scan_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


