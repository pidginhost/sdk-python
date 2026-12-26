# PatchedUpdateStaticSiteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spa** | [**SpaEnum**](SpaEnum.md) |  | [optional] 
**canonical** | **str** |  | [optional] 

## Example

```python
from pidginhost_sdk.models.patched_update_static_site_request import PatchedUpdateStaticSiteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PatchedUpdateStaticSiteRequest from a JSON string
patched_update_static_site_request_instance = PatchedUpdateStaticSiteRequest.from_json(json)
# print the JSON string representation of the object
print(PatchedUpdateStaticSiteRequest.to_json())

# convert the object into a dict
patched_update_static_site_request_dict = patched_update_static_site_request_instance.to_dict()
# create an instance of PatchedUpdateStaticSiteRequest from a dict
patched_update_static_site_request_from_dict = PatchedUpdateStaticSiteRequest.from_dict(patched_update_static_site_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


