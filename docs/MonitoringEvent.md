# MonitoringEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [readonly] 
**kind** | [**MonitoringEventKindEnum**](MonitoringEventKindEnum.md) |  | 
**state** | [**MonitoringEventStateEnum**](MonitoringEventStateEnum.md) |  | 
**created** | **str** |  | [readonly] 
**message** | **str** |  | [readonly] 

## Example

```python
from pidginhost_sdk.models.monitoring_event import MonitoringEvent

# TODO update the JSON string below
json = "{}"
# create an instance of MonitoringEvent from a JSON string
monitoring_event_instance = MonitoringEvent.from_json(json)
# print the JSON string representation of the object
print(MonitoringEvent.to_json())

# convert the object into a dict
monitoring_event_dict = monitoring_event_instance.to_dict()
# create an instance of MonitoringEvent from a dict
monitoring_event_from_dict = MonitoringEvent.from_dict(monitoring_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


