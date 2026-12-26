# StaticToken


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**created_at** | **str** |  | 
**expires_at** | **str** |  | 

## Example

```python
from pidginhost_sdk.models.static_token import StaticToken

# TODO update the JSON string below
json = "{}"
# create an instance of StaticToken from a JSON string
static_token_instance = StaticToken.from_json(json)
# print the JSON string representation of the object
print(StaticToken.to_json())

# convert the object into a dict
static_token_dict = static_token_instance.to_dict()
# create an instance of StaticToken from a dict
static_token_from_dict = StaticToken.from_dict(static_token_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


