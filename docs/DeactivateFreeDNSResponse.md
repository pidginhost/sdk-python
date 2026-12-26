# DeactivateFreeDNSResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | 
**warning** | **str** |  | [optional] 

## Example

```python
from pidginhost_sdk.models.deactivate_free_dns_response import DeactivateFreeDNSResponse

# TODO update the JSON string below
json = "{}"
# create an instance of DeactivateFreeDNSResponse from a JSON string
deactivate_free_dns_response_instance = DeactivateFreeDNSResponse.from_json(json)
# print the JSON string representation of the object
print(DeactivateFreeDNSResponse.to_json())

# convert the object into a dict
deactivate_free_dns_response_dict = deactivate_free_dns_response_instance.to_dict()
# create an instance of DeactivateFreeDNSResponse from a dict
deactivate_free_dns_response_from_dict = DeactivateFreeDNSResponse.from_dict(deactivate_free_dns_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


