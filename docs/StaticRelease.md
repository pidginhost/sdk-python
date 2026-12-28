# StaticRelease


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**created_at** | **str** |  | 
**size** | **int** |  | 
**note** | **str** |  | 
**live** | **bool** |  | 
**stored_bytes** | **int** | Space an earlier version takes by itself. Null when the panel does not report it. | 
**incomplete** | **bool** |  | 

## Example

```python
from pidginhost_sdk.models.static_release import StaticRelease

# TODO update the JSON string below
json = "{}"
# create an instance of StaticRelease from a JSON string
static_release_instance = StaticRelease.from_json(json)
# print the JSON string representation of the object
print(StaticRelease.to_json())

# convert the object into a dict
static_release_dict = static_release_instance.to_dict()
# create an instance of StaticRelease from a dict
static_release_from_dict = StaticRelease.from_dict(static_release_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


