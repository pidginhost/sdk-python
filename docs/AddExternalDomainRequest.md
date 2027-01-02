# AddExternalDomainRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** | The registered domain, without a subdomain. | 
**ip** | **str** | IPv4 address for the zone&#39;s default records. Leave it out to start with an empty zone. | [optional] 

## Example

```python
from pidginhost_sdk.models.add_external_domain_request import AddExternalDomainRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AddExternalDomainRequest from a JSON string
add_external_domain_request_instance = AddExternalDomainRequest.from_json(json)
# print the JSON string representation of the object
print(AddExternalDomainRequest.to_json())

# convert the object into a dict
add_external_domain_request_dict = add_external_domain_request_instance.to_dict()
# create an instance of AddExternalDomainRequest from a dict
add_external_domain_request_from_dict = AddExternalDomainRequest.from_dict(add_external_domain_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


