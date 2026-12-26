# CreatedStaticToken


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**created_at** | **str** |  | 
**expires_at** | **str** |  | 
**value** | **str** |  | 
**deploy_url** | **str** |  | 

## Example

```python
from pidginhost_sdk.models.created_static_token import CreatedStaticToken

# TODO update the JSON string below
json = "{}"
# create an instance of CreatedStaticToken from a JSON string
created_static_token_instance = CreatedStaticToken.from_json(json)
# print the JSON string representation of the object
print(CreatedStaticToken.to_json())

# convert the object into a dict
created_static_token_dict = created_static_token_instance.to_dict()
# create an instance of CreatedStaticToken from a dict
created_static_token_from_dict = CreatedStaticToken.from_dict(created_static_token_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


