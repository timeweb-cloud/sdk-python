# GcScanOut


## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **object** | ID сканирования | 
**ran_at** | **object** | Дата и время запуска сканирования в формате ISO8601 | 

## Example

```python
from timeweb_cloud_api.models.gc_scan_out import GcScanOut

# TODO update the JSON string below
json = "{}"
# create an instance of GcScanOut from a JSON string
gc_scan_out_instance = GcScanOut.from_json(json)
# print the JSON string representation of the object
print GcScanOut.to_json()

# convert the object into a dict
gc_scan_out_dict = gc_scan_out_instance.to_dict()
# create an instance of GcScanOut from a dict
gc_scan_out_form_dict = gc_scan_out.from_dict(gc_scan_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


