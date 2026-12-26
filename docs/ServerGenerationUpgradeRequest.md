# ServerGenerationUpgradeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**generation** | **str** |  | 

## Example

```python
from pidginhost_sdk.models.server_generation_upgrade_request import ServerGenerationUpgradeRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ServerGenerationUpgradeRequest from a JSON string
server_generation_upgrade_request_instance = ServerGenerationUpgradeRequest.from_json(json)
# print the JSON string representation of the object
print(ServerGenerationUpgradeRequest.to_json())

# convert the object into a dict
server_generation_upgrade_request_dict = server_generation_upgrade_request_instance.to_dict()
# create an instance of ServerGenerationUpgradeRequest from a dict
server_generation_upgrade_request_from_dict = ServerGenerationUpgradeRequest.from_dict(server_generation_upgrade_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


