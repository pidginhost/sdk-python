# ChangeStaticRevisionsRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** |  | 
**delete_versions** | **bool** | Required to turn off: all earlier versions are deleted. | [optional] [default to False]

## Example

```python
from pidginhost_sdk.models.change_static_revisions_request import ChangeStaticRevisionsRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeStaticRevisionsRequest from a JSON string
change_static_revisions_request_instance = ChangeStaticRevisionsRequest.from_json(json)
# print the JSON string representation of the object
print(ChangeStaticRevisionsRequest.to_json())

# convert the object into a dict
change_static_revisions_request_dict = change_static_revisions_request_instance.to_dict()
# create an instance of ChangeStaticRevisionsRequest from a dict
change_static_revisions_request_from_dict = ChangeStaticRevisionsRequest.from_dict(change_static_revisions_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


