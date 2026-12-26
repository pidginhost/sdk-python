# GenerationPackage

A server package priced for one hardware generation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**slug** | **str** |  | 
**name** | **str** |  | 
**cpu** | **int** |  | 
**ram** | **int** | Memory, in GB. | 
**disk_size** | **int** | Disk size, in GB. | 
**traffic** | **int** | Included monthly traffic, in TB. | 
**price** | **decimal.Decimal** |  | 
**price_per_hour** | **decimal.Decimal** |  | 

## Example

```python
from pidginhost_sdk.models.generation_package import GenerationPackage

# TODO update the JSON string below
json = "{}"
# create an instance of GenerationPackage from a JSON string
generation_package_instance = GenerationPackage.from_json(json)
# print the JSON string representation of the object
print(GenerationPackage.to_json())

# convert the object into a dict
generation_package_dict = generation_package_instance.to_dict()
# create an instance of GenerationPackage from a dict
generation_package_from_dict = GenerationPackage.from_dict(generation_package_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


