# EmailMessageDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_id** | **str** |  | 
**recipient** | **str** |  | 
**status** | [**EmailMessageStatusEnum**](EmailMessageStatusEnum.md) |  | 
**reason** | **str** | Why the message is delayed or was not delivered. Empty otherwise. | 
**last_event_at** | **str** |  | 
**events** | [**List[EmailMessageEvent]**](EmailMessageEvent.md) |  | 

## Example

```python
from pidginhost_sdk.models.email_message_detail import EmailMessageDetail

# TODO update the JSON string below
json = "{}"
# create an instance of EmailMessageDetail from a JSON string
email_message_detail_instance = EmailMessageDetail.from_json(json)
# print the JSON string representation of the object
print(EmailMessageDetail.to_json())

# convert the object into a dict
email_message_detail_dict = email_message_detail_instance.to_dict()
# create an instance of EmailMessageDetail from a dict
email_message_detail_from_dict = EmailMessageDetail.from_dict(email_message_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


