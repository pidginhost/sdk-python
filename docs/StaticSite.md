# StaticSite


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hosting** | [**StaticHostingStatus**](StaticHostingStatus.md) |  | 
**domain** | **str** |  | 
**names** | **List[str]** |  | 
**state** | **str** |  | 
**spa** | **str** |  | 
**spa_from_file** | **bool** |  | 
**canonical** | **str** |  | 
**live_release** | **str** |  | 
**certificate_expires_at** | **str** |  | 

## Example

```python
from pidginhost_sdk.models.static_site import StaticSite

# TODO update the JSON string below
json = "{}"
# create an instance of StaticSite from a JSON string
static_site_instance = StaticSite.from_json(json)
# print the JSON string representation of the object
print(StaticSite.to_json())

# convert the object into a dict
static_site_dict = static_site_instance.to_dict()
# create an instance of StaticSite from a dict
static_site_from_dict = StaticSite.from_dict(static_site_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


