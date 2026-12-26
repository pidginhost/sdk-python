# LBUpgradeConflictResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**inspection_id** | **str** |  | [optional] 
**convergence** | **str** |  | [optional] 
**level** | **int** |  | [optional] 
**actions** | **List[str]** |  | [optional] 
**blockers** | **List[str]** |  | [optional] 
**can_execute** | **bool** |  | [optional] 
**code** | **str** |  | [optional] 
**message** | **str** |  | [optional] 
**extra** | **Dict[str, object]** |  | [optional] 

## Example

```python
from pidginhost_sdk.models.lb_upgrade_conflict_response import LBUpgradeConflictResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LBUpgradeConflictResponse from a JSON string
lb_upgrade_conflict_response_instance = LBUpgradeConflictResponse.from_json(json)
# print the JSON string representation of the object
print(LBUpgradeConflictResponse.to_json())

# convert the object into a dict
lb_upgrade_conflict_response_dict = lb_upgrade_conflict_response_instance.to_dict()
# create an instance of LBUpgradeConflictResponse from a dict
lb_upgrade_conflict_response_from_dict = LBUpgradeConflictResponse.from_dict(lb_upgrade_conflict_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


