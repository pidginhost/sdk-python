# StaticName


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**state** | **str** |  | 
**proof** | **str** |  | 

## Example

```python
from pidginhost_sdk.models.static_name import StaticName

# TODO update the JSON string below
json = "{}"
# create an instance of StaticName from a JSON string
static_name_instance = StaticName.from_json(json)
# print the JSON string representation of the object
print(StaticName.to_json())

# convert the object into a dict
static_name_dict = static_name_instance.to_dict()
# create an instance of StaticName from a dict
static_name_from_dict = StaticName.from_dict(static_name_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


