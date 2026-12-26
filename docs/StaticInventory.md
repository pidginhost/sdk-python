# StaticInventory


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**complete** | **bool** |  | 
**format** | [**FormatEnum**](FormatEnum.md) |  | 
**base** | **str** |  | 
**hashes** | **str** |  | 

## Example

```python
from pidginhost_sdk.models.static_inventory import StaticInventory

# TODO update the JSON string below
json = "{}"
# create an instance of StaticInventory from a JSON string
static_inventory_instance = StaticInventory.from_json(json)
# print the JSON string representation of the object
print(StaticInventory.to_json())

# convert the object into a dict
static_inventory_dict = static_inventory_instance.to_dict()
# create an instance of StaticInventory from a dict
static_inventory_from_dict = StaticInventory.from_dict(static_inventory_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


