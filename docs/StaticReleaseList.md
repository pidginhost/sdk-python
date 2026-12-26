# StaticReleaseList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[StaticRelease]**](StaticRelease.md) |  | 

## Example

```python
from pidginhost_sdk.models.static_release_list import StaticReleaseList

# TODO update the JSON string below
json = "{}"
# create an instance of StaticReleaseList from a JSON string
static_release_list_instance = StaticReleaseList.from_json(json)
# print the JSON string representation of the object
print(StaticReleaseList.to_json())

# convert the object into a dict
static_release_list_dict = static_release_list_instance.to_dict()
# create an instance of StaticReleaseList from a dict
static_release_list_from_dict = StaticReleaseList.from_dict(static_release_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


