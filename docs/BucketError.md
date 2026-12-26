# BucketError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**detail** | **str** |  | [readonly] 

## Example

```python
from pidginhost_sdk.models.bucket_error import BucketError

# TODO update the JSON string below
json = "{}"
# create an instance of BucketError from a JSON string
bucket_error_instance = BucketError.from_json(json)
# print the JSON string representation of the object
print(BucketError.to_json())

# convert the object into a dict
bucket_error_dict = bucket_error_instance.to_dict()
# create an instance of BucketError from a dict
bucket_error_from_dict = BucketError.from_dict(bucket_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


