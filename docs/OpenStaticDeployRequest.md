# OpenStaticDeployRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**size** | **int** |  | 
**sha256** | **str** |  | 
**note** | **str** |  | [optional] [default to '']

## Example

```python
from pidginhost_sdk.models.open_static_deploy_request import OpenStaticDeployRequest

# TODO update the JSON string below
json = "{}"
# create an instance of OpenStaticDeployRequest from a JSON string
open_static_deploy_request_instance = OpenStaticDeployRequest.from_json(json)
# print the JSON string representation of the object
print(OpenStaticDeployRequest.to_json())

# convert the object into a dict
open_static_deploy_request_dict = open_static_deploy_request_instance.to_dict()
# create an instance of OpenStaticDeployRequest from a dict
open_static_deploy_request_from_dict = OpenStaticDeployRequest.from_dict(open_static_deploy_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


