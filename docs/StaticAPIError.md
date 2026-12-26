# StaticAPIError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**message** | **str** |  | 
**extra** | **Dict[str, object]** |  | 
**line** | **int** |  | [optional] 

## Example

```python
from pidginhost_sdk.models.static_api_error import StaticAPIError

# TODO update the JSON string below
json = "{}"
# create an instance of StaticAPIError from a JSON string
static_api_error_instance = StaticAPIError.from_json(json)
# print the JSON string representation of the object
print(StaticAPIError.to_json())

# convert the object into a dict
static_api_error_dict = static_api_error_instance.to_dict()
# create an instance of StaticAPIError from a dict
static_api_error_from_dict = StaticAPIError.from_dict(static_api_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


