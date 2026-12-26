# CreateStaticTokenRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**expires_on** | **date** |  | 

## Example

```python
from pidginhost_sdk.models.create_static_token_request import CreateStaticTokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateStaticTokenRequest from a JSON string
create_static_token_request_instance = CreateStaticTokenRequest.from_json(json)
# print the JSON string representation of the object
print(CreateStaticTokenRequest.to_json())

# convert the object into a dict
create_static_token_request_dict = create_static_token_request_instance.to_dict()
# create an instance of CreateStaticTokenRequest from a dict
create_static_token_request_from_dict = CreateStaticTokenRequest.from_dict(create_static_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


