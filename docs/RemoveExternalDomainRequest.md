# RemoveExternalDomainRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **str** | A domain you added, or one that still waits for proof. | 

## Example

```python
from pidginhost_sdk.models.remove_external_domain_request import RemoveExternalDomainRequest

# TODO update the JSON string below
json = "{}"
# create an instance of RemoveExternalDomainRequest from a JSON string
remove_external_domain_request_instance = RemoveExternalDomainRequest.from_json(json)
# print the JSON string representation of the object
print(RemoveExternalDomainRequest.to_json())

# convert the object into a dict
remove_external_domain_request_dict = remove_external_domain_request_instance.to_dict()
# create an instance of RemoveExternalDomainRequest from a dict
remove_external_domain_request_from_dict = RemoveExternalDomainRequest.from_dict(remove_external_domain_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


