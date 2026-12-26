# StaticHostingStatus


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** |  | 
**reason** | **str** |  | 
**checked_at** | **str** |  | 

## Example

```python
from pidginhost_sdk.models.static_hosting_status import StaticHostingStatus

# TODO update the JSON string below
json = "{}"
# create an instance of StaticHostingStatus from a JSON string
static_hosting_status_instance = StaticHostingStatus.from_json(json)
# print the JSON string representation of the object
print(StaticHostingStatus.to_json())

# convert the object into a dict
static_hosting_status_dict = static_hosting_status_instance.to_dict()
# create an instance of StaticHostingStatus from a dict
static_hosting_status_from_dict = StaticHostingStatus.from_dict(static_hosting_status_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


