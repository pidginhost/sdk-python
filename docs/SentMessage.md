# SentMessage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | **str** |  | 
**message_id** | **str** | Id of the message to this recipient in the message history. | 
**status** | [**SentMessageStatusEnum**](SentMessageStatusEnum.md) | An unknown message may have been sent. Check the history before you send it again.  * &#x60;queued&#x60; - queued * &#x60;failed&#x60; - failed * &#x60;unknown&#x60; - unknown | 

## Example

```python
from pidginhost_sdk.models.sent_message import SentMessage

# TODO update the JSON string below
json = "{}"
# create an instance of SentMessage from a JSON string
sent_message_instance = SentMessage.from_json(json)
# print the JSON string representation of the object
print(SentMessage.to_json())

# convert the object into a dict
sent_message_dict = sent_message_instance.to_dict()
# create an instance of SentMessage from a dict
sent_message_from_dict = SentMessage.from_dict(sent_message_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


