# StaticSiteList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**results** | [**List[StaticSite]**](StaticSite.md) |  | 

## Example

```python
from pidginhost_sdk.models.static_site_list import StaticSiteList

# TODO update the JSON string below
json = "{}"
# create an instance of StaticSiteList from a JSON string
static_site_list_instance = StaticSiteList.from_json(json)
# print the JSON string representation of the object
print(StaticSiteList.to_json())

# convert the object into a dict
static_site_list_dict = static_site_list_instance.to_dict()
# create an instance of StaticSiteList from a dict
static_site_list_from_dict = StaticSiteList.from_dict(static_site_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


