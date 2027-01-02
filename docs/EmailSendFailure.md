# EmailSendFailure


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | 
**messages** | [**List[SentMessage]**](SentMessage.md) |  | [optional] 

## Example

```python
from pidginhost_sdk.models.email_send_failure import EmailSendFailure

# TODO update the JSON string below
json = "{}"
# create an instance of EmailSendFailure from a JSON string
email_send_failure_instance = EmailSendFailure.from_json(json)
# print the JSON string representation of the object
print(EmailSendFailure.to_json())

# convert the object into a dict
email_send_failure_dict = email_send_failure_instance.to_dict()
# create an instance of EmailSendFailure from a dict
email_send_failure_from_dict = EmailSendFailure.from_dict(email_send_failure_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


