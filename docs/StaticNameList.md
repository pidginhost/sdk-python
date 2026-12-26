# StaticNameList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[StaticName]**](StaticName.md) |  | 

## Example

```python
from pidginhost_sdk.models.static_name_list import StaticNameList

# TODO update the JSON string below
json = "{}"
# create an instance of StaticNameList from a JSON string
static_name_list_instance = StaticNameList.from_json(json)
# print the JSON string representation of the object
print(StaticNameList.to_json())

# convert the object into a dict
static_name_list_dict = static_name_list_instance.to_dict()
# create an instance of StaticNameList from a dict
static_name_list_from_dict = StaticNameList.from_dict(static_name_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


