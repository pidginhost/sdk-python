# StaticBadRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**message** | **str** |  | 
**extra** | **Dict[str, object]** |  | 
**line** | **int** |  | [optional] 

## Example

```python
from pidginhost_sdk.models.static_bad_request import StaticBadRequest

# TODO update the JSON string below
json = "{}"
# create an instance of StaticBadRequest from a JSON string
static_bad_request_instance = StaticBadRequest.from_json(json)
# print the JSON string representation of the object
print(StaticBadRequest.to_json())

# convert the object into a dict
static_bad_request_dict = static_bad_request_instance.to_dict()
# create an instance of StaticBadRequest from a dict
static_bad_request_from_dict = StaticBadRequest.from_dict(static_bad_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


