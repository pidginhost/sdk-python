# StaticDeployError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | 
**message** | **str** |  | 
**line** | **int** |  | 

## Example

```python
from pidginhost_sdk.models.static_deploy_error import StaticDeployError

# TODO update the JSON string below
json = "{}"
# create an instance of StaticDeployError from a JSON string
static_deploy_error_instance = StaticDeployError.from_json(json)
# print the JSON string representation of the object
print(StaticDeployError.to_json())

# convert the object into a dict
static_deploy_error_dict = static_deploy_error_instance.to_dict()
# create an instance of StaticDeployError from a dict
static_deploy_error_from_dict = StaticDeployError.from_dict(static_deploy_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


