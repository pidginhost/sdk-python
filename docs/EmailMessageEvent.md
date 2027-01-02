# EmailMessageEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**EmailMessageStatusEnum**](EmailMessageStatusEnum.md) |  | 
**time** | **str** |  | 
**bounce_type** | **str** |  | [readonly] 
**classification** | **str** |  | [readonly] 
**response_code** | **int** |  | [readonly] 
**response_text** | **str** |  | [readonly] 

## Example

```python
from pidginhost_sdk.models.email_message_event import EmailMessageEvent

# TODO update the JSON string below
json = "{}"
# create an instance of EmailMessageEvent from a JSON string
email_message_event_instance = EmailMessageEvent.from_json(json)
# print the JSON string representation of the object
print(EmailMessageEvent.to_json())

# convert the object into a dict
email_message_event_dict = email_message_event_instance.to_dict()
# create an instance of EmailMessageEvent from a dict
email_message_event_from_dict = EmailMessageEvent.from_dict(email_message_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


