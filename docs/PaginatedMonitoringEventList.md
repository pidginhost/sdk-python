# PaginatedMonitoringEventList


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** |  | 
**next** | **str** |  | [optional] 
**previous** | **str** |  | [optional] 
**results** | [**List[MonitoringEvent]**](MonitoringEvent.md) |  | 

## Example

```python
from pidginhost_sdk.models.paginated_monitoring_event_list import PaginatedMonitoringEventList

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedMonitoringEventList from a JSON string
paginated_monitoring_event_list_instance = PaginatedMonitoringEventList.from_json(json)
# print the JSON string representation of the object
print(PaginatedMonitoringEventList.to_json())

# convert the object into a dict
paginated_monitoring_event_list_dict = paginated_monitoring_event_list_instance.to_dict()
# create an instance of PaginatedMonitoringEventList from a dict
paginated_monitoring_event_list_from_dict = PaginatedMonitoringEventList.from_dict(paginated_monitoring_event_list_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


