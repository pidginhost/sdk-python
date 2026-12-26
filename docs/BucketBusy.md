# BucketBusy


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [readonly] 
**extra** | **Dict[str, object]** |  | [readonly] 

## Example

```python
from pidginhost_sdk.models.bucket_busy import BucketBusy

# TODO update the JSON string below
json = "{}"
# create an instance of BucketBusy from a JSON string
bucket_busy_instance = BucketBusy.from_json(json)
# print the JSON string representation of the object
print(BucketBusy.to_json())

# convert the object into a dict
bucket_busy_dict = bucket_busy_instance.to_dict()
# create an instance of BucketBusy from a dict
bucket_busy_from_dict = BucketBusy.from_dict(bucket_busy_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


