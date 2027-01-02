# ExternalDomain


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** |  | [readonly] 
**status** | [**ExternalDomainStatusEnum**](ExternalDomainStatusEnum.md) |  | [readonly] 
**nameservers** | **List[str]** | Set exactly these at the domain&#39;s registrar. | [readonly] 
**txt_name** | **str** | Name of the TXT record that also proves control. | [readonly] 
**txt_value** | **str** | Value of that TXT record. | [readonly] 
**ends_at** | **str** | When the domain is dropped if nothing changes. Null when it is in use. | [readonly] 

## Example

```python
from pidginhost_sdk.models.external_domain import ExternalDomain

# TODO update the JSON string below
json = "{}"
# create an instance of ExternalDomain from a JSON string
external_domain_instance = ExternalDomain.from_json(json)
# print the JSON string representation of the object
print(ExternalDomain.to_json())

# convert the object into a dict
external_domain_dict = external_domain_instance.to_dict()
# create an instance of ExternalDomain from a dict
external_domain_from_dict = ExternalDomain.from_dict(external_domain_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


