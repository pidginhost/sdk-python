# ActivateStaticReleaseRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accept_incomplete** | **bool** |  | [optional] [default to False]

## Example

```python
from pidginhost_sdk.models.activate_static_release_request import ActivateStaticReleaseRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ActivateStaticReleaseRequest from a JSON string
activate_static_release_request_instance = ActivateStaticReleaseRequest.from_json(json)
# print the JSON string representation of the object
print(ActivateStaticReleaseRequest.to_json())

# convert the object into a dict
activate_static_release_request_dict = activate_static_release_request_instance.to_dict()
# create an instance of ActivateStaticReleaseRequest from a dict
activate_static_release_request_from_dict = ActivateStaticReleaseRequest.from_dict(activate_static_release_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


