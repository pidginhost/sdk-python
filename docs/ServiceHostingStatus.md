# ServiceHostingStatus

Only static subscriptions have an account status in PH Panel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** |  | 
**reason** | **str** |  | 
**checked_at** | **str** |  | 

## Example

```python
from pidginhost_sdk.models.service_hosting_status import ServiceHostingStatus

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceHostingStatus from a JSON string
service_hosting_status_instance = ServiceHostingStatus.from_json(json)
# print the JSON string representation of the object
print(ServiceHostingStatus.to_json())

# convert the object into a dict
service_hosting_status_dict = service_hosting_status_instance.to_dict()
# create an instance of ServiceHostingStatus from a dict
service_hosting_status_from_dict = ServiceHostingStatus.from_dict(service_hosting_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


