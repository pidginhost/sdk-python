# ToggleCloudVMAccessRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | The state to set. Without it the current state is flipped. | [optional] 

## Example

```python
from pidginhost_sdk.models.toggle_cloud_vm_access_request import ToggleCloudVMAccessRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ToggleCloudVMAccessRequest from a JSON string
toggle_cloud_vm_access_request_instance = ToggleCloudVMAccessRequest.from_json(json)
# print the JSON string representation of the object
print(ToggleCloudVMAccessRequest.to_json())

# convert the object into a dict
toggle_cloud_vm_access_request_dict = toggle_cloud_vm_access_request_instance.to_dict()
# create an instance of ToggleCloudVMAccessRequest from a dict
toggle_cloud_vm_access_request_from_dict = ToggleCloudVMAccessRequest.from_dict(toggle_cloud_vm_access_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


