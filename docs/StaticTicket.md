# StaticTicket


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**ticket** | **str** |  | 
**upload_url** | **str** |  | 
**expires_at** | **str** |  | 
**slice_bytes** | **int** |  | 
**archive_bytes** | **int** |  | 

## Example

```python
from pidginhost_sdk.models.static_ticket import StaticTicket

# TODO update the JSON string below
json = "{}"
# create an instance of StaticTicket from a JSON string
static_ticket_instance = StaticTicket.from_json(json)
# print the JSON string representation of the object
print(StaticTicket.to_json())

# convert the object into a dict
static_ticket_dict = static_ticket_instance.to_dict()
# create an instance of StaticTicket from a dict
static_ticket_from_dict = StaticTicket.from_dict(static_ticket_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


