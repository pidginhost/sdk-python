# StaticTokenList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[StaticToken]**](StaticToken.md) |  | 

## Example

```python
from pidginhost_sdk.models.static_token_list import StaticTokenList

# TODO update the JSON string below
json = "{}"
# create an instance of StaticTokenList from a JSON string
static_token_list_instance = StaticTokenList.from_json(json)
# print the JSON string representation of the object
print(StaticTokenList.to_json())

# convert the object into a dict
static_token_list_dict = static_token_list_instance.to_dict()
# create an instance of StaticTokenList from a dict
static_token_list_from_dict = StaticTokenList.from_dict(static_token_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


