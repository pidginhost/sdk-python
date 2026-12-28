# StaticRevisions


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | **bool** |  | 
**enabled** | **bool** |  | 
**keep** | **int** |  | 
**pending** | **bool** |  | 
**versions** | **int** |  | 
**bytes** | **int** |  | 

## Example

```python
from pidginhost_sdk.models.static_revisions import StaticRevisions

# TODO update the JSON string below
json = "{}"
# create an instance of StaticRevisions from a JSON string
static_revisions_instance = StaticRevisions.from_json(json)
# print the JSON string representation of the object
print(StaticRevisions.to_json())

# convert the object into a dict
static_revisions_dict = static_revisions_instance.to_dict()
# create an instance of StaticRevisions from a dict
static_revisions_from_dict = StaticRevisions.from_dict(static_revisions_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


