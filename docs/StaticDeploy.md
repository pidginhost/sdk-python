# StaticDeploy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**state** | **str** |  | 
**note** | **str** |  | 
**size** | **int** |  | 
**received** | **int** |  | 
**notices** | **List[str]** |  | 
**error** | [**StaticDeployError**](StaticDeployError.md) |  | 
**created_at** | **str** |  | 

## Example

```python
from pidginhost_sdk.models.static_deploy import StaticDeploy

# TODO update the JSON string below
json = "{}"
# create an instance of StaticDeploy from a JSON string
static_deploy_instance = StaticDeploy.from_json(json)
# print the JSON string representation of the object
print(StaticDeploy.to_json())

# convert the object into a dict
static_deploy_dict = static_deploy_instance.to_dict()
# create an instance of StaticDeploy from a dict
static_deploy_from_dict = StaticDeploy.from_dict(static_deploy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


